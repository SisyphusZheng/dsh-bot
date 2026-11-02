# 最终发布决策（0.0.1）

决策时间：2026-11-02。依据是本轮实测证据，不是历史 PASS 的转述。

## 1. 决策结果

# RESULT B：0.0.1 ENGINEERING-COMPLETE / UAT-INCOMPLETE

- **工程层（E）：PASS。**
- **安全：无 P0，无已知可达授权绕过。**
- **用户验收层（U）：部分通过，整体仍未 PASS**（真人语音十轮、TCC、物理桌面交互、30 分钟连续使用、故障注入未完成）。
- **发行层（R）：NOT-STARTED**（未签名/未公证，按计划 DEFERRED 到 0.1.0）。

因此：**不宣布 0.0.1 正式稳定版，保留 0.0.1 候选身份。** 待用户完成 U 层剩余项后，可升级为 RESULT A（0.0.1 STABLE）。不存在 RESULT C 的条件——没有 P0，也没有核心功能 FAIL。

## 2. 逐条对照发布条件

| 条件 | 状态 | 证据 |
|---|---|---|
| 工程门禁通过 | PASS | `verify-local.sh` exit 0：Node 401/401、Vitest 607 + 2 显式 skip、Python 105/105、typecheck 5/5、build 9/9 |
| 构建通过 | PASS | `build-macos.sh` exit 0，`PASS packaged source identity: 884fdb12…` |
| 原生验收通过 | PASS | base 15/15；B2 native 8 PASS + 1 BLOCKED-ENVIRONMENT；三轮稳定 3/3 |
| 产物身份明确 | PASS | DMG `127551d1…`、app.asar `cb4a4581…`、构建源码 `884fdb12`，见 ARTIFACT-IDENTITY |
| 无 P0 | PASS | 审批专项四项均非 P0（含独立红队复核） |
| 无未解释的关键 FAIL | PASS | 18/18 门禁；唯一 FAIL 项（首轮 C6）已定位为验收脚本自身版本断言并修复后复跑 |
| 真实 Provider 可用 | **PASS** | 6 轮真实模型对话、真实工具执行 |
| 真人语音十轮 | **BLOCKED-EXTERNAL** | 无真人发声/麦克风 |
| TTS 打断 | **BLOCKED-EXTERNAL** | 同上 |
| 工具执行 | **PASS** | 真实 `bash` 工具、真实副作用 |
| 审批安全 | **PASS（无 P0）** | 允许一次 → 副作用；拒绝 → 无副作用；revision 矩阵 6/6 |
| Hindsight 真实个人库 | **PASS** | 写入 → 退出 → 重启 → 新会话 → 正确召回 |
| TCC | **BLOCKED-EXTERNAL** | 需真人授权 |
| 核心桌面交互 | 部分 PASS | 自动项全 PASS；物理穿透/Spaces/多屏未测 |
| 退出和重启 | **PASS** | 本轮两次实测 |
| 诊断日志不泄露密钥 | PASS（既有覆盖） | `test_voice_errors.py` 脱敏用例、`session-telemetry/redact` spec |
| 用户数据可回滚 | PASS | 476 MiB 完整备份 + 原字节还原配置 + 登录项无变化 |

## 3. 与"正式稳定版"的差距（只剩 U 层）

要让本轮决策升级为 RESULT A，需要且仅需要：

1. 真人语音十轮（外放 + 蓝牙耳机），包含欢迎语后短问候、抢话、TTS 播放中打断、停止播报 vs 停止任务。
2. TCC 授权（麦克风必需；辅助功能/屏幕录制按实际功能需要）。
3. 物理桌面交互：鼠标穿透、Spaces、多屏（若有多屏设备）。
4. 连续使用 ≥ 30 分钟 + 一次网络中断恢复 + 一次 Worker 恢复。
5. 审批"始终允许"两步确认与撤销面板的人工确认。

这些都不需要改代码，只需要用户在本机按 [DELIVERY-0.0.1.md](DELIVERY-0.0.1.md) 的清单执行并回填结果。

## 4. 是否可以进入 0.0.2 规划

可以。0.0.1 的工程与安全结论已经稳定，0.0.2 的范围不应因为 0.0.1 的 UAT 未完成而被阻塞；但 0.0.1 的**发布**仍应等待 U 层。0.0.2 的登记项见 [REMAINING-ISSUES.md](REMAINING-ISSUES.md) §3。

## 5. 本次决策不做的事

- 不重构建 DMG（无产物相关源码变化，且磁盘余量低于构建守卫阈值）。
- 不修改产品源码（无 P0）。
- 不推送、不建 PR/tag/Release、不触发 Actions。
- 不覆盖 `/Applications/dsh-bot.app`。
- 不删除真实 Hindsight 数据或测试事实（清理需另行授权）。
