# Linux 运维监控实验室

基于 Prometheus + Grafana + Alertmanager 搭建的主机与数据库监控体系，
涵盖告警通道、故障注入演练与量化复盘。

## 架构

    被监控机 (CentOS 7.9, 172.27.91.187)
    ├── MariaDB 5.5.68      :3306
    ├── node_exporter       :9100
    └── mysqld_exporter     :9104
            │
            │ VPC 内网
            ▼
    监控机 (Ubuntu 22.04, 8.155.141.166)
    ├── Prometheus          :9090
    ├── Alertmanager        :9093
    ├── webhook-dingtalk    :8060
    │       └──> 钉钉机器人
    └── Grafana             :3000

## 已实现

- 跨机采集：exporter 部署于独立主机，经 VPC 内网 IP 采集，非 localhost
- 告警规则：磁盘水位、时钟偏差、实例存活、MySQL 存活、业务流速
- 通知链路：Alertmanager → prometheus-webhook-dingtalk → 钉钉机器人，
  含 firing / resolved 双向通知
- 故障演练：磁盘写满、时钟偏差、MySQL 停止、业务停摆
- 量化复盘：MTTD / MTTR 分阶段拆解，见 docs/incidents.md

## 监控项

| 维度 | 指标 | 检测目标 |
|---|---|---|
| 主机存活 | up{job="node"} | exporter 是否在线 |
| 磁盘水位 | node_filesystem_avail_bytes | 资源告急 |
| 时钟偏差 | node_time_seconds 与 timestamp() 之差 | 时间漂移 |
| MySQL 存活 | mysql_up | 数据库可连接 |
| 采集存活 | up{job="mysql"} | 监控是否失明 |
| 业务流速 | rate(mysql_global_status_questions[1m]) | 业务是否在跑 |

前三项检"资源与进程"，后三项检"服务与业务"。
层次不同，缺一不可。

## 故障演练记录

完整时间线与根因分析见 docs/incidents.md：

| 演练 | 类型 | 关键结论 |
|---|---|---|
| 磁盘写满（第一轮） | 资源耗尽 | for: 1m 长于故障时长，仅到 pending，通知未发出 |
| 磁盘写满（第二轮） | 资源耗尽 | for 调至 30s 后 firing，送达 66.5s |
| 时钟偏差 | 配置缺陷 | 混入采集陈旧时间，改用 timestamp() 后稳定 5ms |
| MySQL 停止 | 服务消失 | mysql_up=0，MTTD 41.7s；进程起来≠可连接 |
| 业务停摆 | 业务中断 | mysql_up 恒为 1，MySQLDown 无感，MTTD 113.1s |

## 监控截图

### 演练 A：MySQL 停止（服务消失）

![MySQL 存活状态](docs/screenshots/02-mysql-down.jpg)

mysql_up 于 20:10:43 由 1 变 0，20:11:55 恢复，凹陷宽度 72 秒，
与 MTTR 实测值 72.063s 一致。

同期 exporter 始终存活：

![Exporter 存活](docs/screenshots/03-exporter-alive.jpg)

up{job="mysql"} 全程为 1，说明 MySQL 已不可用而采集链路正常。
MySQLDown 触发、MySQLExporterDown 不触发，二者互补覆盖两种失效。

### 演练 B：业务停摆（MySQL 健康，业务中断）

![业务流速](docs/screenshots/01-traffic-drop.jpg)

questions 速率由 40/s 跌至 0.5/s（后者为 exporter 自身开销），
MTTD 113s。图中第二个峰为恢复期残留进程叠加所致，
其后归零即为最终清理完成。

## 关键结论

1. for 压制期可预测
   三次演练（30s / 30s / 60s）实测值均精确等于配置值，
   不受 scrape_interval 影响。

2. 快指标与慢指标
   mysql_up 为瞬时值，检测延迟 ≤ 15s；
   rate(...[1m]) 为窗口函数，需等历史数据滑出，延迟约 53s。
   同一类"业务不可用"，MTTD 相差 2.7 倍，
   根因是指标类型，不是配置差异。

3. 观测者效应
   exporter 自身采集约占 0.5/s 的查询开销，
   使"无流量"永远无法归零。只能量化扣除，不能消除。

4. 指标陷阱清单
   com_select 被 exporter 过滤，指标根本不存在；
   questions 含采集噪声，阈值须按数量级而非归零设定；
   时钟偏差须用 timestamp() 取抓取时刻，不能用 time()。

## 目录结构

    .
    ├── docker-compose.yml      # 四服务编排
    ├── prometheus.yml          # 采集与规则配置
    ├── alertmanager.yml        # 告警路由
    ├── rules/
    │   ├── node.yml            # 主机资源告警
    │   ├── clock.yml           # 时钟偏差告警
    │   └── mysql.yml           # MySQL 存活与业务流速
    └── docs/
        └── incidents.md        # 故障演练与排查记录

## 部署

    # 1. 准备配置文件后启动
    docker-compose up -d

    # 2. 确认服务就绪
    docker-compose ps
    curl -s localhost:9090/-/ready

    # 3. Grafana 接入
    #    浏览器打开 http://<host>:3000
    #    数据源 URL 填 http://prometheus:9090

## 说明

- dingtalk.yml 含机器人 token，已加入 .gitignore，不纳入版本控制
- 所有服务通过 docker-compose 编排，配置文件与仓库保持同步
- 演练产生的指标曲线与告警截图见项目文档
- MySQLNoTraffic 的适用前提是单业务独占实例。多业务共用同一实例时，
  整体速率不会归零，该告警无法定位是哪个业务停了
