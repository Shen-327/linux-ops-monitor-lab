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
