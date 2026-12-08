# Linux 运维监控实验室

基于 Prometheus + Grafana + Alertmanager 搭建的主机监控体系，
涵盖告警通道、故障注入演练与量化复盘。

## 架构

    被监控机 (CentOS 7.9)                监控机 (Ubuntu 22.04)
    ├── node_exporter :9100  ──┐          ├── Prometheus   :9090
    │                          ├─ VPC 内网 ┤    ├─ 指标采集
    └── (mysqld_exporter)      ┘          │    ├─ 规则评估
                                          │    └─ 告警推送
                                          ├── Alertmanager :9093
                                          ├── webhook-dingtalk
                                          │    └─→ 钉钉群
                                          └── Grafana      :3000

## 已实现

- 跨机采集：node_exporter 部署于独立主机，经 VPC 内网 IP 采集，非 localhost
- 告警规则：磁盘水位、时钟偏差、实例存活
- 通知链路：Alertmanager → prometheus-webhook-dingtalk → 钉钉机器人，
  含 firing / resolved 双向通知
- 故障演练：磁盘写满（含 for 参数调优对照实验）、时钟偏差排查
- 量化复盘：MTTD / MTTR 分阶段拆解，见 docs/incidents.md

## 故障演练记录

完整时间线与根因分析见 docs/incidents.md：

| 演练 | 类型 | 关键结论 |
|---|---|---|
| 磁盘写满（第一轮） | 资源耗尽 | for: 1m 长于故障持续时间，告警仅到 pending，通知从未发出 |
| 磁盘写满（第二轮） | 资源耗尽 | for 调整为 30s 后成功 firing，送达 66.5s |
| 时钟偏差 | 配置缺陷 | 告警表达式混入采集陈旧时间，改用 timestamp() 后偏差稳定在 5ms |

## 目录结构

    .
    ├── docker-compose.yml      # 四服务编排
    ├── prometheus.yml          # 采集与规则配置
    ├── alertmanager.yml        # 告警路由
    ├── rules/
    │   ├── node.yml            # 主机资源告警
    │   └── clock.yml           # 时钟偏差告警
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
