# 最终发布决策（0.0.1）

决策时间：2026-11-02（第三轮收尾）。对象：源码与产物同一提交 `42052107ccf78513d904e09be6e61d79b5518abb`，DMG SHA-256 `a97fb231ffe4842c3123d3f87a28dec60ca5e73625394fd337b9eb585ec15041`。

## 1. 决策结果

# RESULT B：0.0.1 ENGINEERING-COMPLETE / UAT-INCOMPLETE

- **工程（E）：PASS。** 同一 DMG 上 `verify-local` exit 0、生产构建 exit 0、原生 base 15/15、B2 native 9/9、三轮稳定 3/3、门禁 18/18，且源码与产物是同一提交。
- **安全：PASS（无 P0）。** 审批四项全部定级 P1/P2；本轮已修复 D-02（P1）并把 `ask-once` 的宽泛授权入口按 fail-closed 停用（P2→关闭），遗留仅为 P2/P3 与需真人参与的服务端确认问题。
- **用户验收（U）：部分通过。** 真实 Provider、真实工具、审批允许/拒绝、真实个人 Hindsight 写入与重启+新会话召回均已实测 PASS；**真人语音十轮、TCC 授权、物理桌面交互、30 分钟连续使用、故障注入仍未完成**。
- **发行（R）：NOT-STARTED。** ad-hoc 签名、未公证、无更新源；按计划 DEFERRED 到 0.1.0。

因此**不宣布 0.0.1 STABLE**。当前候选是"工程与安全门禁全部通过、仅缺真人验收"的稳定候选；用户完成 §4 的真人项目后即可升级为 RESULT A。

**用户确认（2026-11-02，收尾后）**：用户已确认接受 RESULT B 结论与 §4 的真人验收计划；未要求推翻工程结论、未要求重开开发周期，也未提出新的发布条件。真人项目完成后按 §2 门禁逐条复核即可升级。

## 2. RESULT A 门禁逐条对账

| 门禁 | 状态 | 证据 |
|---|---|---|
| 工程门禁 | PASS | `verify-local` exit 0：Node 409/409、Vitest 611 passed + 2 显式 skip、Python 105/105、typecheck 5/5、build 9/9 |
| 生产构建 | PASS | `build-macos.sh` exit 0；`PASS packaged source identity: 42052107…`；`dshBuildDirty=false` |
| 原生启动/退出/重启 | PASS | base 15/15（含两次 LaunchServices、bridge、web boot、memory、两次 shutdown、descriptor 清理） |
| 产物身份明确 | PASS | 源码 = 构建 = 最终 HEAD；DMG/asar SHA 见 ARTIFACT-IDENTITY |
| 无未解释 FAIL | PASS | 首轮验收失败已定位为 Documents TCC 提示（环境），迁移 user-data 后 15/15 + 9/9 |
| 无 P0 | PASS | APPROVAL-SECURITY-REVIEW + 独立红队对账 |
| D-02 已解决 | PASS | `bubble-visibility.ts` + 回归测试；见 D02-APPROVAL-ONBOARDING.md |
| ask-once 无宽泛授权入口 | PASS | 失败关闭停用；见 ASK-ONCE-SECURITY.md |
| Legacy endpoint 不绕过校验 | PASS | `/approval` 仍需 Bearer 令牌，且不再有窗口放行 |
| Revision 校验有效 | PASS | 安全矩阵 6/6；`REVISION_MISMATCH` |
| 重复请求无重复副作用 | PASS | 审批只结算一次（矩阵第 2/3 项） |
| 用户数据安全 | PASS | 备份 476 MiB + 原字节还原 + 登录项无变化 |
| 日志不泄露凭据 | PASS | `test_voice_errors` 脱敏用例；打包扫描无凭据 |
| 真实 Provider | PASS | 6 轮，延迟 3.7–10.9 s |
| 真人语音十轮 | **BLOCKED-EXTERNAL** | 无真人发声/麦克风 |
| TTS 打断 / 外放 / 蓝牙 | **BLOCKED-EXTERNAL** | 同上；蓝牙设备未连接 |
| TCC | **BLOCKED-EXTERNAL** | 需真人在系统设置授权（本轮还发现 Documents 提示会阻挡自动化） |
| 工具执行 / 审批 / 问答 | 工具与审批 PASS；问答 `NOT-TESTED` | 真机 API 路径缺少问答触发 |
| Hindsight 真实数据 | PASS | 写入 → 重启 → 新会话召回；测试事实已按授权精确删除 |
| 测试记忆精确删除 | PASS | 73→72，`deleted:1 verified:true`；见 HINDSIGHT-CLEANUP.md |
| 桌宠与气泡 | 自动 PASS；物理项 BLOCKED | C1/C2/C3/C4 PASS |
| 30 分钟连续使用 | **NOT-TESTED** | 本轮真实会话约 12 分钟 |
| 退出与重启 | PASS | 两次实测 |

## 3. 本轮修复与产物

- 修复提交 `078d0ba7d0`：D-02 气泡归属 + `ask-once` 失败关闭停用 + 测试。
- 产物重建于 `42052107`（含修复），验收、稳定、门禁全部在该产物上重跑，**不继承旧 DMG 证据**。
- 旧候选 `884fdb12`（SHA `127551d1…`）保留用于回滚，不含本轮修复。

## 4. 升级到 RESULT A 所需（只差真人，不需改代码）

1. 真人语音十轮（外放 + 蓝牙耳机）：欢迎语后短问候、抢话、TTS 播放中打断、停止播报 vs 停止任务。
2. TCC：麦克风授权；若在 Documents 内运行会另有 Documents 提示，按系统提示点"允许"即可。
3. 物理桌面交互：鼠标穿透、Spaces、多屏（若有多屏）、全屏。
4. 连续使用 ≥ 30 分钟 + 一次网络中断恢复 + 一次 Worker 恢复。
5. 审批 UI 人工项：始终允许两步确认、撤销面板、问答单选/多选/文本。
6. 错误 Key / 网络不可达 / 就地重试的真实故障注入（可用隔离 Profile）。

清单与操作步骤见 [DELIVERY-0.0.1.md](DELIVERY-0.0.1.md)。

## 5. 本次决策不做的事

- 不推送、不建 PR/tag/Release、不触发 Actions、不修改 main。
- 不覆盖 `/Applications/dsh-bot.app`，不删除真实数据（唯一测试记忆已按授权删除）。
- 不把旧候选的验收结论沿用到新产物。
- 不把真人语音、TCC、物理交互标记为 PASS。
