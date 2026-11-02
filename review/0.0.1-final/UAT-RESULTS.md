# UAT 结果总表（0.0.1 最终候选）

> **最终候选复验（2026-11-02 23:40）：** 本轮修复后重建的产物为 `dsh-bot-0.0.1-42052107-mac-arm64-unsigned.dmg`，SHA-256 `a97fb231ffe4842c3123d3f87a28dec60ca5e73625394fd337b9eb585ec15041`，702,295,947 B，app.asar `8fc4f577…`，构建源码 = 最终 HEAD `42052107`。在该产物上重跑：base **15/15 PASS**、B2 native **9/9 PASS（含 C5）**、三轮稳定 **3/3 PASS**、门禁 **18/18 PASS**。下表中原有"自动项"结论在此产物上重新取得；真实 Provider / Hindsight / 审批的真实数据结论沿用同一产品路径（数据操作不依赖构建），并已在本文与 [UAT-APPROVAL.md](UAT-APPROVAL.md)/[UAT-HINDSIGHT.md](UAT-HINDSIGHT.md) 中记录。上一候选 `884fdb12`（SHA `127551d1…`）不含本轮 D-02/ask-once 修复，已被取代并保留用于回滚。

对象（下表）：DMG `dsh-bot-0.0.1-884fdb12-mac-arm64-unsigned.dmg`，SHA-256 `127551d1…`，构建源码 `884fdb12`。状态词表严格按任务书：`PASS` / `FAIL` / `BLOCKED-EXTERNAL` / `BLOCKED-ENVIRONMENT` / `NOT-TESTED` / `DEFERRED`。**NOT-TESTED 不写成 PASS。**

## 1. 总表

| 项 | 状态 | 证据 | 说明 |
|---|---|---|---|
| C2 安装与首次启动 | **PASS**（启动）/ `BLOCKED-EXTERNAL`（Gatekeeper 首开提示） | 本机从复制后的 App 启动，bridge 3 s、memory 6 s；DMG 内 App 身份见 ARTIFACT-IDENTITY | 产物为本地构建、无 quarantine 标记，系统未弹 Gatekeeper 提示；"未放行新包"的真实首开需用户从下载来源验证 |
| C3 TCC | `BLOCKED-EXTERNAL` | 权限对话框需真人点击 | 本轮未授予/拒绝任何权限，未伪造结论 |
| C4 真实 Provider（正确凭据） | **PASS** | 真实 LLM 6 轮，延迟 3.7–10.9 s，回复为模型生成 | 见 UAT-APPROVAL / UAT-HINDSIGHT |
| C4 错误凭据 / 网络不可达 / 就地重试 | `NOT-TESTED` | — | 需要篡改用户凭据或断开网络；错误分类已有 fixture 级覆盖（`test_voice_errors.py` 等），但未做真实 Provider 故障注入 |
| C5 真人语音十轮 | `BLOCKED-EXTERNAL` | 无真人发声、无真麦克风输入 | 详见 UAT-VOICE |
| C6 工具执行 | **PASS** | 真实 `bash` 工具调用 2 次创建 `/tmp/uat-approval-probe.txt`（内容 `uat-ok`） | 无审批（/tmp 在允许范围） |
| C6 审批：允许一次 | **PASS** | 真实 escalation 审批 → `/v2/command interaction.resolve allowed-once` → HTTP 200 → `~/uat-approval-probe.txt` 生成（12 B，内容 `uat-approval`） | 见 UAT-APPROVAL |
| C6 审批：拒绝 | **PASS** | 第二个 escalation → `rejected` → HTTP 200 → `~/uat-rejected-probe.txt` **不存在** | 副作用被正确阻止 |
| C6 审批：持久授权 / 撤销 | `NOT-TESTED` | — | 需要 UI 两步确认点击；本轮用 API 直接决定，未走"始终允许" |
| C6 问答（单选/多选/文本） | `NOT-TESTED` | — | 真实 Provider 未触发问答交互；fixture 级已覆盖（`presentation.test.mjs`、`conversation-service.test.mjs`） |
| C7 隔离库记忆 | **PASS** | 隔离 user-data 下真实写入 + 新会话 + 重启召回（本轮早期阶段） | 与真实库分开记录 |
| C7 真实个人 Hindsight 库 | **PASS** | 备份 476 MiB → 真实库写入「蓝色鲸鱼-884fdb12」→ 退出重启 → 新会话 → 正确召回 | 见 UAT-HINDSIGHT |
| C8 桌面交互（自动可测部分） | **PASS** | 上一轮同 DMG 的 B2 native：气泡首显、层级、焦点不抢、HID 拖动边缘几何、退出重启清理 | 详见 UAT-DESKTOP |
| C8 物理交互（鼠标穿透 / Spaces / 全屏 / 多屏） | `BLOCKED-EXTERNAL` / `BLOCKED-ENVIRONMENT` | 单屏、需真人物理操作 | 多屏与全屏为环境阻塞 |
| C8 Dock / 菜单栏 / 通知 / 右键菜单 | `NOT-TESTED` | — | 需真人观察；代码路径已有单测 |
| C9 稳定性（三轮） | **PASS** | 同一 DMG 3/3 轮首次启动成功，`firstAttemptSuccesses=3` | 上一轮同 DMG 证据，`stability-summary.json` |
| C9 连续使用 30 分钟 | **NOT-TESTED** | 本轮真实会话约 12 分钟、6 轮 | 未达 30 分钟要求，不冒充 |
| C9 网络中断恢复 / Worker 恢复 | `NOT-TESTED` | — | 需要断网/杀 Worker，属故障注入 |
| C9 退出与重启 | **PASS** | 退出 2–3 s，descriptor 清理、端口 59100 释放、无残留进程；重启 bridge 3 s / memory 6 s | 本轮两次重启实测 |

## 2. 本轮发现的缺陷

| 编号 | 缺陷 | 定级 | 处理 |
|---|---|---|---|
| D-01 | **从只读 DMG 挂载卷直接双击运行会挂起**：进程存活但无任何 Electron helper、不产生 bridge、不写 user-data | P3（文档/使用方式） | 未改代码。属 macOS 常规约束（应拖入"应用程序"），但需要在交付说明中明确写出，避免用户误判为启动失败 |
| D-02 | 审批气泡在引导（onboarding）激活期间被抑制，可导致审批不可见直到 120 s 超时（fail-closed） | P1（可用性，无授权后果） | 本轮不改（需重建 DMG）；登记 0.0.2，见 REMAINING-ISSUES |
| D-03 | `ask-once` 模式下"始终允许此操作"实际打开 30 分钟任意 escalation 自动放行窗口，与按钮文案不符（非默认模式） | P2 | 登记 0.0.2 |
| D-04 | `/approval` 的 grant 先于校验/决议写入，决定失败时仍留持久授权 | P2 | 登记 0.0.2 |
| D-05 | `always-allow` 只能经 legacy `/approval`（v2 无 grant 命令），`confirmExact` 仅客户端断言 | P2（架构） | 登记 0.0.2 |

## 3. 结论口径

- E 层：PASS（工程门禁 + 构建 + 原生自动验收 + 三轮稳定，绑定同一 DMG）。
- U 层：**部分通过**。真实 Provider、工具执行、审批允许/拒绝、真实个人 Hindsight 写入与跨会话/重启召回、退出重启均已实测 PASS；**真人语音十轮、TCC、物理桌面交互、30 分钟连续使用、故障注入仍未测**，因此 U 层整体仍为 `BLOCKED-EXTERNAL`，不得记为 PASS。
- R 层：NOT-STARTED（未签名/未公证）。


## 4. 最终候选（42052107）复验补充

| 项 | 结果 |
|---|---|
| base 原生 15 阶段 | 15/15 PASS（两次 LaunchServices、bridge、web boot 与同会话导航、memory 写入/跨会话/重启召回、两次 shutdown、descriptor 清理） |
| B2 native 9 项 | 9/9 PASS（C0-preconditions、C0-launch-ready、C1 气泡首显、C2 层级、C3 焦点、C4 边缘几何、**C5 缺失记忆诊断（旧候选为环境阻塞，本轮 PASS）**、C6 snapshot 契约 14/14、C7 退出重启） |
| 三轮稳定 | 3/3 PASS，`firstAttemptSuccesses=3`，同一 DMG SHA |
| 门禁 | 18/18 PASS；`workspaceHead == sourceCommit` |
| D-02 修复验证 | 纯逻辑回归 4/4（旧门控吞审批 vs 新规则展示审批）；真机复现仍在人工清单 |
| ask-once 停用验证 | 决策策略单测（250/250）；UI 选项禁用由设置页代码保证，需真人确认观感 |
| 打包安全 | 无凭据/私人数据；两项 P3 卫生项（见 PACKAGING-SECURITY.md） |
| 环境插曲 | 在 `~/Documents` 路径下验收会触发 macOS Documents TCC 提示导致启动阻塞；移出 Documents 后通过。属环境，不是产品缺陷 |
