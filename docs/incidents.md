# 故障演练记录

## 2026-12-04 磁盘可用率低于 10%（loop 盘故障注入）

环境：Prometheus / Grafana / Alertmanager 部署于监控机（ECS 2C2G 按量），
     被监控端 node_exporter 部署于另一台主机，通过 VPC 内网采集（172.27.91.187:9100）。

| 时间点 | 时刻 | 事件 |
|---|---|---|
| T0 | 20:10:27.8 | 开始注入，dd 写 2G loop 盘 |
| T1 | 20:10:47.4 | 写满，可用率 0% |
| T2 | 20:11:00 | Prometheus 首个 <10% 采样，告警进入 pending |
| T3 | 20:11:18 | 人工处置，rm 清理 |
| T4 | 20:11:45 | 指标恢复 93.6%，告警转 inactive |

MTTD = 32s（T0→T2）｜MTTR = 77s（T0→T4）

根因：/mnt/labdisk 为 2G loop 文件系统，容量不足；
     同类风险 —— /tmp 未独立分区时，写入会直接吃满根分区。

发现的问题：for: 1m 长于本次故障持续时间（50s），
          告警仅进入 pending 未 firing，通知通道未被触发。

改进：
1. 磁盘类慢变量 for 保持 1m，突增场景另加短窗口规则（1m 窗口 + 5% 阈值）
2. 增加容量预测告警 predict_linear(node_filesystem_avail_bytes[6h], 4*3600) < 0
3. 告警分级：warning 走 IM，critical 走电话
