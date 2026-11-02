# UAT · 稳定性

对象：同一 DMG（`127551d1982d70a9640cc921e559b23a873984a16376a2943a4b76c70c0fc015`）。

## 1. 三轮同包稳定性（PASS）

| 轮 | 首次启动尝试 | bridge | memory | 退出清理 | 记忆写入/召回 |
|---|---|---|---|---|---|
| 1 | attempt 1 成功（11 s 出现 bridge） | 写入、退出清理 | 银行 `whalegirl:bot`、写入退出清理 | PASS | 写入 + 召回 PASS |
| 2 | attempt 1 成功 | 同上 | 同上 | PASS | PASS |
| 3 | attempt 1 成功 | 同上 | 同上 | PASS | PASS |

汇总（`native/stability/summary.json`）：`status=PASS`、`rounds=3`、`firstAttemptSuccesses=3`、`sameShaEveryRound=true`；每轮使用独立 user-data/DSH_HOME，没有复用上一轮的进程或数据。

## 2. 本轮真实使用稳定性

| 项 | 结果 |
|---|---|
| 真实 Provider 会话 | 6 轮，约 12 分钟，无崩溃、无 error 帧、无卡死 |
| 退出 | 两次退出均在 2–3 s 内完成，`bridge.json` 被清理，端口 59100 释放，无残留进程 |
| 重启 | 两次重启，bridge 3 s、memory 6 s 就绪 |
| 会话轮换 | `POST /sessions/create` 200，新 session 正常接管 |
| 孤儿进程 | 未发现（`pgrep` 无残留、`lsof` 端口空闲） |
| Memory 生命周期 | 真实库启动/退出正常，104 MiB 未变 |

## 3. 未达标的稳定性项（不冒充）

| 要求 | 状态 | 原因 |
|---|---|---|
| 连续使用 ≥ 30 分钟 | `NOT-TESTED` | 本轮真实会话约 12 分钟，未达要求 |
| 至少一次网络中断与恢复 | `NOT-TESTED` | 需要断网故障注入 |
| 至少一次 Worker 恢复 | `NOT-TESTED` | 需要杀 Worker 进程，属故障注入 |
| 强制杀进程后的恢复 | `NOT-TESTED` | 任务书不要求做危险的强制杀进程操作 |
| 长期稳定（小时级） | `DEFERRED` | 三轮机械回放不构成长期稳定证明 |

## 4. 结论

"同一 DMG 三轮独立安装/启动/退出 + 首次尝试成功"这一门禁（B2-G18）成立，且本轮真实 Provider 使用期间没有出现新的稳定性问题。但"连续 30 分钟 + 故障注入"仍未做，稳定性结论不能外推为长期稳定。


## 5. 最终候选（42052107）三轮复验

修复后重建的产物（SHA `a97fb231…`）重新跑了三轮独立安装/启动/退出：

- `status=PASS`、`rounds=3`、`firstAttemptSuccesses=3`、同一 DMG SHA；
- 每轮独立 user-data/DSH_HOME，含 Memory 持久化重启检查（写入 → 退出 → 重启 → 语义召回）；
- 运行位置：`/tmp/dsh-accept-wt/.mvv-build/acceptance-final/native/stability`（避免 Documents TCC 提示）。

旧候选 `884fdb12` 的三轮结果保留在 `attempt` 历史中，不作为本产物的证据。
