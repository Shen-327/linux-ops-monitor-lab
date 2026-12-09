# 故障演练与排查记录

环境：Prometheus v2.53.0 / Grafana 11.1 / Alertmanager v0.27，
      部署于监控机（ECS 2C2G 按量，Ubuntu 22.04，docker-compose）；
      被监控端 node_exporter v1.8.2 部署于另一台主机，经 VPC 内网采集
      （172.27.91.187:9100），scrape_interval / evaluation_interval 均为 15s。

---

## 1. 2026-12-04 磁盘可用率低于 10%（for: 1m，告警未送达）

| 时间点 | 时刻 | 事件 |
|---|---|---|
| T0 | 20:10:27.8 | 开始注入，dd 写 2G loop 盘 |
| T1 | 20:10:47.4 | 写满，可用率 0% |
| T2 | 20:11:00 | 首个 <10% 采样，告警进入 pending |
| T3 | 20:11:18 | 人工处置，rm 清理 |
| T4 | 20:11:45 | 指标回到 93.6%，告警转 inactive |
| T5 | 21:xx:xx | 手机钉钉收到告警 | 距 T0 约 68 秒 |


MTTD = 32s ｜ MTTR = 77s

**关键结论**：`for: 1m` 的压制期长于本次故障持续时间（约 50s），
告警只走到 pending 就被解除，**通知通道从未被触发**。
即：监控"看见了"，但没人"被告知"。

---

## 2. 2026-12-05 同一故障，for 调至 30s（告警成功送达）

| 时间点 | 时刻 | 事件 | 间隔 |
|---|---|---|---|
| T0 | 20:10:02.8 | 开始注入，dd 写 2G loop 盘 | — |
| T1 | 20:10:22.5 | 写满，ENOSPC，可用率 0% | 19.3s（写入耗时） |
| T2 | 20:10:39.3 | 首个 <10% 采样，告警进入 pending | 16.8s（纯检测延迟） |
| T3 | 20:11:09.3 | 进入 firing，Alertmanager 收到（startsAt） | 30.0s（压制期） |
| T4 | 20:13:20.8 | 人工处置完成，rm 清理 | 131.5s（人工响应） |
| T5 | 20:13:2x.x | 手机钉钉收到告警（含第三方推送延迟 2–5s） | — |

检测延迟 T2−T0 = 36.5s ｜ 送达 T3−T0 = 66.5s ｜ MTTR T4−T0 = 197.9s

### 调优前后对照

| 轮次 | for | 故障持续 | 结果 | 送达时间 |
|---|---|---|---|---|
| 12-04 | 60s | 约 50s | 仅 pending，通知未发出 | ∞ |
| 12-05 | 30s | 约 90s | firing，Alertmanager 收到 | 66.5s |

改动的价值不是"快了几秒"，而是从"发不出去"变成"发得出去"。
根因分析：告警条件成立后又被解除，压制期未走完即作废，
因此 for 必须短于需要被捕获的最短故障持续时间。

### MTTR 构成拆解

| 阶段 | 耗时 | 优化手段 |
|---|---|---|
| 故障注入 | 19.3s | 实验设计，不可优化 |
| 系统检测 | 16.8s | 缩短 scrape_interval（15s → 5s） |
| 压制期 | 30.0s | 调小 for，或对 critical 级别设 for: 0s |
| 人工响应 | 131.5s | runbook 预案化（rm 命令本身 <1s） |

结论：MTTR 的瓶颈不在"人处置得慢"，而在检测与压制。
仅优化 for 一项，送达时间即从不可达降至 66.5s。

---

## 3. 时钟偏差告警的表达式缺陷（误报排查）

**现象**：巡检执行 `node_time_seconds - time()`，200 秒内结果在
-2.67s 至 +17.02s 间大幅跳动，误判为"被监控机时钟快速漂移 9%"。

**排查**：
- 被监控端 `chronyc tracking` 显示 System time 仅 0.00009s，
  Frequency 44.6 ppm（晶振正常，日漂约 3.8s），与观测到的剧烈跳动不符
- 观测值全部落在 0 ~ -15s 区间，该范围恰等于 scrape_interval

**定位**：`node_time_seconds` 是**上次采集瞬间**的时间值（样本最多陈旧 15s），
而 `time()` 是**评估瞬间**的时间。两者相减等于
「真实偏差 − 样本陈旧时间」，陈旧时间在 0~15s 内随机，
因此产生 0~-15s 的伪抖动。**是表达式错误，不是时钟故障。**

**修正**：

    node_time_seconds - timestamp(node_time_seconds)

`timestamp()` 返回该样本被采集时 Prometheus 自身的时间戳，
被减数与减数同源、同一时刻，差值即真实偏差。

**验证**：修正后偏差稳定在 **4.9 毫秒**。

**教训**：PromQL 中比较两个"时间"时，必须确认二者来自同一时刻。
监控系统的指标语义若理解错误，规则本身会成为噪声源。
告警上线前应先用一段时间验证其稳定性，确认无持续误报。

---

## 4. node_exporter 未注册为系统服务（重启即失联）

**现象**：主机停机后重新启动，采集目标从 up 变为 down，
`systemctl status node_exporter` 报 `Unit not found`。

**排查**：`ps -ef | grep node_exporter` 显示进程由
`./node_exporter --web.listen-address=:9100` 在解压目录直接启动（11-30 起），
未注册 systemd 服务，主机重启后进程消失。

**处置**：将二进制安装至 /usr/local/bin，编写 unit 文件，
`systemctl enable --now node_exporter`，`kill` 掉游离进程。

**教训**：判断服务是否"装好"的标准不是"当前可访问"，而是"重启后能自启"。
检查项：`systemctl is-enabled` → enabled、`systemctl is-active` → active。
用 nohup / 直接执行启动的进程，等于在赌它不被重启、不挂掉。
**故障演练中应固定包含"重启主机"这一项。**

---

## 5. 环境类问题

- **Docker Hub 不可达**：`dial tcp 199.59.150.40:443 i/o timeout`，
  系 DNS 污染。阿里云镜像加速器返回 not found，改用公共镜像源
  （docker.1ms.run）后拉取成功。
- **webhook-dingtalk v2.x 不支持命令行参数**：`--ding.profile` 已废弃，
  启动即报 `path 'config.yml' does not exist` 并循环重启，
  须改用挂载 config.yml + `--config.file` 方式。

**通知链路验证（2026-12-08）**：
钉钉自定义机器人（关键词 FIRING）→ prometheus-webhook-dingtalk v2.1.0 → 群消息。
手工注入测试告警，端到端送达成功，标题 `[FIRING:1]`，中文无乱码。
至此链路完整：采集 → 检测 → 压制 → 送达 → 人看到。

---

## 6. 2026-12-08 MySQL 停止（服务消失类故障，告警成功送达）

**故障注入**：`systemctl stop mariadb`（宿主 MariaDB 5.5.68 @ 172.27.91.187）
**监控链路**：mysqld_exporter 0.15.1 (:9104) → Prometheus → Alertmanager → 钉钉

| 时间点 | 时刻 | 事件 | 间隔 |
|---|---|---|---|
| T0 | 20:10:43.019 | systemctl stop mariadb | — |
| T1 | 20:10:43.975 | stop 返回，服务已死 | 0.956s（停止耗时） |
| T2 | 20:10:54.702 | MySQLDown 进 pending（activeAt） | 11.683s（检测延迟） |
| T3 | 20:11:24.702 | 进 firing，钉钉送达（startsAt） | 30.000s（压制期） |
| T4 | 20:11:52.903 | 开始恢复 | 28.201s（人工响应） |
| T5 | 20:11:55.082 | SELECT 1 成功，业务恢复 | 2.179s（InnoDB recovery） |

**MTTD = 41.683s　MTTR = 72.063s**

**结论**：
1. T3−T2 精确等于 30.000s，与 12-05 磁盘演练的 30.0s 独立复现一致，
   证明 `for` 压制期是可预测常数；检测延迟 T2−T0 落在 0~scrape_interval(15s)
   区间内，11.683s 是抓取相位造成的随机结果，不是配置问题。
2. T4−T5 为 InnoDB 打开 ibdata1、回放 redo log 的窗口。此期间进程已存在、
   mysql_up 可能已变 1，但业务连接仍然失败。**恢复判定必须使用业务探针
   （SELECT 1 成功），不能用 systemctl is-active 或进程存在性**，
   否则 MTTR 会被系统性低估。本次数据量仅 18MB，窗口 2.179s；
   生产库 redo 更大时该窗口可放大到分钟级。
3. 人工响应 28.201s 占 MTTR 的 39%，是最大的可控项。
   改进优先级应放在"缩短人收到通知到动手的链路"，而非调优 InnoDB 参数。

**与第 1、2 条（磁盘）的本质区别**：磁盘是资源告急，业务可能存活；
MySQL 停止是服务消失，业务必然中断。告警语义不同，处置动作也不同。

**改进**：
1. 恢复判定改用业务探针（SELECT 1 成功），而非进程/端口状态。
2. 新增 MySQLExporterDown（`up{job="mysql"} == 0`）与 MySQLDown 互补：
   exporter 自身失效时 mysql_up 指标会直接消失，`mysql_up == 0` 无法匹配
   不存在的序列，告警不会触发。仅靠 MySQLDown 会留下监控盲区。

---

## 7. 2026-12-08 业务停摆（无流量告警，MySQL 健康但业务中断）

**故障注入**：kill 业务查询脚本（持续 SELECT 压测），MySQL 全程健康
**监控指标**：rate(mysql_global_status_questions[1m])，阈值 < 3
**告警**：MySQLNoTraffic（for: 1m）

| 时间点 | 时刻 | 事件 | 间隔 |
|---|---|---|---|
| T0 | 20:45:46.624 | 停止业务查询 | — |
| T1 | ~20:46:25 | rate 跌破阈值 3（1.47） | ~38s（窗口滑落） |
| T2 | 20:46:39.702 | 进 pending（activeAt） | 53.078s |
| T3 | 20:47:39.702 | 进 firing，钉钉送达（startsAt） | 60.000s（压制期） |
| T4 | 20:48:28.373 | 恢复业务查询 | 48.671s（人工响应） |
| T5 | ~20:48:40 | rate 回升，告警解除 | ~12s |

**MTTD = 113.078s　业务中断总时长 = 161.749s**
**速率落差：39.18/s → 0.51/s（76 倍）**

**结论**：
1. 与第 6 条对比，MTTD 从 41.7s 增至 113.1s，根因不是配置而是**指标类型**：
   mysql_up 为瞬时值，下一次抓取即可反映（≤15s）；
   rate(...[1m]) 为窗口函数，故障后需等窗口内历史数据滑出（约 53s）才能跌破阈值。
   缩短 MTTD 只能缩窗口或降阈值，代价是抗噪能力下降，属固有权衡。
2. T3−T2 实测 60.000s，与第 1/2 条（30.0s）、第 6 条（30.000s）一致，
   三次不同 for 配置均精确等于设定值，说明 for 是基于 activeAt 的定时器，
   不受 scrape_interval 影响。
3. 空闲基线稳定在 0.51~0.64/s，全部来自 mysqld_exporter 自身采集开销
   （实测：exporter 运行时 1.45/s，停止后 0.15/s）。
   此为**观测者效应**：监控行为本身改变了被观测值，只能量化扣除，无法消除。
   阈值 3 位于噪声（0.55）与业务（39）之间，两侧余量均 > 5 倍。

**与第 6 条的本质区别**：
第 6 条中 mysql_up = 0，MySQLDown 可捕获；
本条中 mysql_up 恒为 1、端口通、SELECT 1 成功，**MySQLDown 完全无感**，
只有 MySQLNoTraffic 能发现。"服务存活"与"业务运转"是两个独立维度，
必须分别监控。

**能力边界（已知局限）**：
MySQLNoTraffic 检测的是"实例整体是否静默"。若多业务共用同一实例，
停掉其中一个业务时整体速率仍大于阈值，该告警不会触发，
无法定位"哪个业务停了"。多业务场景需按 user/db 维度拆分统计。

**改进**：
1. 业务侧增加直接埋点（如每分钟上报业务请求数），不依赖数据库侧间接推断。
2. 对关键业务建立独立实例或独立账号，使速率指标具备业务语义。

---

## 8. MySQLNoTraffic 持续误报 14 小时（告警规则缺乏基线对比）

**现象**：12-08 20:54 起 MySQLNoTraffic 持续 firing，至 12-09 11:36
未解除，历时 14 小时 42 分。Alertmanager 按 repeat_interval: 1h
重复推送，累计十余条 FIRING，无一条对应真实故障。

**排查**：
1. 确认业务脚本已停止：ps 无 biz.sh；Questions 10 秒仅增 11，
   即 exporter 自身采集开销。
2. 确认告警为持续状态而非反复触发：
   activeAt = 2026-12-08T12:54:39Z，startsAt = 12:55:39Z，全程未变。
3. 确认空转基线与阈值：空闲 rate 稳定 0.55，阈值 3，永不可能解除。

**根因**：
规则 rate(mysql_global_status_questions[1m]) < 3 使用绝对阈值，
无法区分"业务中断"与"业务本就空闲"。夜间、周末、无人使用时
该值天然接近 0，告警必然长期驻留。
配置阶段只验证了"故障时是否触发"（召回率），
未验证"正常空闲时是否静默"（精确率）。

**修复**：
改为相对基线突降检测：

    rate(mysql_global_status_questions[5m])
      < 0.2 * avg_over_time(rate(mysql_global_status_questions[5m])[1h:5m])

语义：当前 5 分钟速率低于近 1 小时均值的 20% 才告警。
空闲期当前值与基线持平，比值接近 1，不误报；
业务骤停时基线仍处高位，比值趋近 0，准确触发。
同时将 repeat_interval 由 1h 恢复为 4h（1h 系演练期临时值）。

**附带发现：修复后未收到 RESOLVED**

改规则后 Prometheus 中告警转为 inactive，但钉钉未收到 RESOLVED。
原因：Alertmanager 状态全部存于内存，随后执行 restart alertmanager
导致其告警历史清空。重启后从 Prometheus 拉取时该告警已不存在，
Alertmanager 无从得知"曾经有过"，故不发送 RESOLVED。
该行为本身正确，但暴露一条运维约束：
Alertmanager 重启会丢失全部告警状态与 silence 规则。

**链路验证方法（可复用）**

绕过 Prometheus，直接向 Alertmanager 注入测试告警，
10 秒内可确认"Alertmanager → webhook → 钉钉"是否完好：

    # 触发
    curl -X POST -H "Content-Type: application/json" -d '[{
      "labels": {"alertname": "LinkTest", "severity": "warning"},
      "annotations": {"summary": "链路测试，可忽略"}
    }]' http://localhost:9093/api/v2/alerts

    # 解除（v2 API 不支持 DELETE，需重发并指定 endsAt 为过去时间）
    curl -X POST -H "Content-Type: application/json" -d '[{
      "labels": {"alertname": "LinkTest", "severity": "warning"},
      "annotations": {"summary": "链路测试，可忽略"},
      "endsAt": "2020-01-01T00:00:00Z"
    }]' http://localhost:9093/api/v2/alerts

双向均收到即为链路正常。实测 FIRING 11:43 / RESOLVED 11:46，
延迟源于 group_interval: 1m。

**结论**：
1. 告警验收应含两个方向：该响时响（召回率）、不该响时静（精确率）。
   本次仅验证前者，导致精确率为 0——14 小时十余条通知全为误报。
2. 绝对阈值适用于资源类指标（磁盘水位、可用内存），
   因其正常值有明确边界；速率类指标必须配合基线对比，
   否则会被业务作息放大为噪声。
3. 长期驻留的误报会引发告警疲劳（alert fatigue），
   值班人员逐渐忽略通知，真实故障来临时反而漏看，
   危害大于完全没有告警。
4. "不响了"不等于"修好了"，必须用独立手段验证通道本身仍可用。

**遗留**：
1. repeat_interval 属调试参数，应与生产配置分离；
   warning 级应设更长重复周期或聚合发送。
2. Alertmanager 单点部署，重启丢失状态。生产需 3 节点集群
   （--cluster.* 参数 gossip 同步），silence 另行备份。

**与第 7 条的关系**：
第 7 条证明该规则在故障场景下有效（MTTD 113s，成功送达）；
本条证明该规则在正常场景下失效。
规则有效性必须由两个方向共同验证，单一场景通过不构成验收。
