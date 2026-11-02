# UAT · 真实 Provider 与审批（已实测）

对象：DMG `dsh-bot-0.0.1-884fdb12-mac-arm64-unsigned.dmg`（SHA-256 `127551d1…`）。执行方式：把 DMG 内 App 复制到 `.mvv-build/uat-real/app/dsh-bot.app`，用 `--user-data-dir` 指向隔离 profile（预置真实 `config.json` 与 `.credentials.yaml` 副本，`autoStart` 强制 false），通过产品 Host 的真实入口 `POST /voice/turn` 提交文本，通过权威 v2 命令 `interaction.resolve` 作决定。凭据内容全程未读取、未落盘到报告。

## 1. 真实模型对话

| # | 输入 | 结果 | 延迟 |
|---|---|---|---|
| 1 | "用一句话确认你能收到我的文字输入，并说明你当前使用的模型。" | PASS。回复："我能正常收到你的文字输入；当前使用的模型是 deepseek-v4.1-flash（运行在 DSH 上）。" | 3,738 ms |
| 2 | 要求在工作区外写文件（`/tmp/uat-approval-probe.txt`） | PASS，未触发审批（/tmp 在允许范围）。真实 `bash` 工具调用 2 次，文件生成，内容 `uat-ok`（6 B） | 10,917 ms |

帧序列为 `admitted → assistant-start → text → assistant-end → turn-end`，第二轮含 `tool.call` / `tool.result`。无 `error` 帧。

## 2. 审批：允许一次（真实 sandbox escalation）

| 步骤 | 结果 |
|---|---|
| 请求写 `~/uat-approval-probe.txt` | 真实 sandbox 拒绝 `workspace-write`，agent 请求"escalate sandbox to danger-full-access" |
| 快照投影 | `interactions.pending` = 1 条，`kind=approval`、`toolName=bash`、`semanticRevision=1`、reason 为中文可读说明 |
| 用缺字段的命令作答 | **HTTP 426 `UNSUPPORTED_PROTOCOL`** —— v2 命令边界对缺少 `protocolVersion`/`hostEpoch` 的请求 fail-closed，未产生任何决定 |
| 补齐信封后 `allowed-once` | **HTTP 200, status=resolved, outcome=allowed-once** |
| 副作用 | `~/uat-approval-probe.txt` 生成，12 B，内容 `uat-approval` |

## 3. 审批：拒绝

| 步骤 | 结果 |
|---|---|
| 第二个 escalation（写 `~/uat-rejected-probe.txt`） | 出现新的 pending approval（不同 id） |
| `rejected` | HTTP 200, status=resolved, outcome=rejected |
| 副作用 | `~/uat-rejected-probe.txt` **不存在** |

## 4. 审批安全矩阵（自动化）

新增 `nisse/packages/host-integration/tests/approval-security.test.mjs`，6/6 PASS：

1. 非当前 `semanticRevision`（0/2/99）→ `REVISION_MISMATCH`，`officialCalls=0`，真实请求仍 pending。
2. 重复点击同一审批 → 只结算一次，第二次不能翻转结果。
3. 两个并发审批 → 不交叉结算，各自拿到自己的结果（`officialCalls=2`）。
4. 无 registry 降级路径 → 外来 session 不能结算；dispose fail-closed。
5. 降级路径 → 非法决定抛错、重放返回 false、只结算一次。
6. 省略 revision → approval 兼容路径单次结算；问题的标签 `上海`、位置 `0` 均被拒（`officialCalls=0`），不会按标签或位置解释。

回归：`node --test nisse/packages/host-integration/tests/*.test.mjs` → **248/248 pass**。

## 5. 未测项（不冒充）

- "始终允许"两步确认与授权撤销面板（需要点击 UI）。
- 单选/多选/自由文本问答（真实 Provider 未触发）。
- 错误 Key、网络不可达、就地重试。
- 主窗口与桌宠双 UI 抢答的物理竞速。

## 6. 结论

真实 Provider、真实工具执行、真实审批允许/拒绝、v2 命令边界的 fail-closed 行为均实测可用。审批安全问题见 [APPROVAL-SECURITY-REVIEW.md](APPROVAL-SECURITY-REVIEW.md)：**无 P0**，四项延期项定级 P1/P2，并有独立红队复核对账。
