# 审批系统 P0 安全专项审计（0.0.1 收尾）

审计对象：`work/0.0.1-release` HEAD `36199bda6e74ca78d8f5dbb1af9f0f2fe3dd0be4`，与交付 DMG（构建源码 `884fdb12cda0e930a2a43ca4953322710d76c6a0`）的差异只含一个验收脚本与文档，见 [ARTIFACT-IDENTITY.md](ARTIFACT-IDENTITY.md)。本文件只回答一件事：这四项延期项里是否存在必须在 0.0.1 修复的 P0。

## 0. 结论

**未发现 P0。0.0.1 不因审批系统而阻断。** 四项全部定级为 P1/P2，均不构成可达的授权绕过、过期审批误批或重复副作用。本轮不修改产品源码，只新增一份可执行的安全矩阵测试（`nisse/packages/host-integration/tests/approval-security.test.mjs`，6/6 PASS）。

判定依据不是"看起来合理"，而是三条硬事实：

1. **唯一裁决者未变**。官方 DSH approval 请求由 `createInteractionMirror.ask()` 建立，其 `finish()` 是唯一结算点（`nisse/packages/host-integration/lib/interactions.mjs:112-129`）；产品侧任何路径最终都只是给这一个 promise 一个答案。
2. **所有入口都要求本机回环令牌**。Host 路由在分发前统一校验 `Bearer <bridge token>`（`lib/index.js:1463-1467`），旧端点不是匿名可达面。
3. **revision 绕过在有 registry 时不可达**。registry 订阅 mirror 的每个新请求（`lib/interaction-registry.mjs:2124-2128` → `onMirrorRequest` → `adoptMirrorView`），approval/question 请求必然生成记录，因此 `/approval` 的 `pendingView` 缺失分支只在 registry 创建失败（`lib/index.js:373-380` 的 try/catch 把 `registry` 留为 `null`）时成立——那一状态下根本不存在 revision。

## 1. 审批权威链（A1）

```
DSH 官方 approval/request 瀑布
        │  (Cordis waterfall, 官方仍持有生命周期)
        ▼
createInteractionMirror.ask('approval')            lib/interactions.mjs:93-160
        │  生成 UUID id、120s 超时、AbortSignal 绑定
        ├──► emit('approval.request')  ──► v2 snapshot store ──► 桌宠气泡
        ├──► subscribeRequests ──► InteractionRegistry.adoptMirrorView（产品身份/语义/回执）
        └──► forward(...) 官方瀑布：等待任一 answerer 作答
                 │
                 ▼
     三条作答路径，全部收敛到 item.finish()：
       1. v2 命令 interaction.resolve → registry.resolve → registry 内部 mirror.answer → finish
       2. 旧 HTTP /approval            → registry.resolve（有 pendingView 时）
                                       → mirror.answer（registry 不可用时，降级）
       3. 其它官方 answerer（主窗口）  → forward 的 promise resolve → finish('official')
```

- 权威状态：官方请求本身（DSH）。产品侧唯一投影：`InteractionRegistry` 记录（`state: pending/resolving/resolved/cancelled/expired/unknown`）+ v2 snapshot。
- 二次写入不存在：`finish()` 第一行 `if (!pending.delete(id)) return`（`interactions.mjs:113`），一个请求只能结算一次。
- 双 UI 竞速已被测：先到者结算，后到者拿到最终状态（既有 `interaction-registry.test.mjs` 与新增安全矩阵第 2 项）。

## 2. `/approval` fallback 的 revision 问题（A2）

**正常路径如何校验**：`registry.resolve()` 在 `resolveForRecord` 里比较 `cmd.semanticRevision !== record.semanticRevision` → `REVISION_MISMATCH`（`interaction-registry.mjs:1590-1593`）；问题选项 id 由 `stableOptionId(..., record.semanticRevision, ...)` 生成（`:141`），revision 不同即 id 不同，旧 id 必然 `INVALID_ANSWER`。

**fallback 为什么存在**：registry 创建失败（插件初始化异常被 `index.js:373-380` 捕获）时，审批仍需可用，否则 host 完全无法处理官方请求。

**可达性**：`registry === null`（初始化失败）或 `pendingView` 缺失。后者在健康 Host 中不可达——`onMirrorRequest` 对每个 approval/question 都建记录，只有非 approval/question 的 kind 才返回 null（`:2208-2210`）。因此 fallback = **降级路径**，不是正常路径。

**降级路径是否安全**（新增矩阵实测，`approval-security.test.mjs`）：

| 场景 | 结果 |
|---|---|
| 无 registry 时作答一次 | 官方请求被结算，`mirror.snapshot()` 变空 |
| 同一请求二次作答 | 返回 `false`，不会二次结算 |
| 外来 session 作答 | 返回 `false`，请求仍 pending |
| 非法决定（如 `cancelled`） | 抛 `Invalid approval decision` |
| dispose（进程退出） | 以 `cancelled` 失败关闭，不让 Agent 挂起 |

**是否可能对过期请求批准 / 旧回答作用于新请求**：降级状态没有 revision 概念，也不存在"同一 id 的旧选项"——approval 请求 id 是 UUID，每次新建；问题请求在降级状态下同样按 revision-scoped option id 作答不可行，因为没有 registry 就没有稳定选项 id，UI 只会走 legacy 提交。**在健康 Host 中**：stale revision 被 `REVISION_MISMATCH` 拒绝（矩阵第 1 项，revision 0/2/99 全部拒绝，`officialCalls=0`）。

**缺失 revision（`null`）时会发生什么**：`resolve` 跳过 mismatch 分支（设计上的兼容路径）。安全性由两点兜底：(a) approval 只有一次呈现，revision 恒为 1；(b) 问题答案按 revision-scoped option id 校验，缺失 revision 时按标签或位置提交会被拒（矩阵第 6 项实测 `INVALID_ANSWER`/rejected，`officialCalls=0`）。因此这不是"用简单时间戳或文本匹配代替身份校验"，也不是可用绕过。

**结论：P2（降级模式缺少持久回执/幂等摘要），非 P0。**

## 3. "始终允许"仅存在于 legacy 端点（A3）

- **是否有活跃触发路径**：有，且是当前唯一的持久授权入口。桌宠 UI 需要**两步确认**：先点 secondary 动作 `grant-confirm` 置 `persistentDraft=true`（`product/pet/src/companion-presentation.mjs:1497`），再点允许，才发 `/approval { decision:'always-allow', confirmExact:true }`（`:1509-1516`）。v2 契约只接受 `allowed-once|rejected`（`lib/contracts.mjs:164`）。
- **鉴权**：`/approval` 与其它路由一样要求 `Bearer` 回环令牌（`lib/index.js:1463-1467`），不是任意本地进程可写。
- **授权范围**：grant 的键是对 `{toolName, cwd, arguments}` 规范化后的 SHA-256（`lib/approval-policies.mjs:12-15,41-46`），精确到本次操作参数；文件 0600、原子 rename 写入。
- **撤销**：桌宠「持续授权」面板读 `/policies` 并 `DELETE /policies?id=…`（`companion-presentation.mjs:1532,1703`），`policies.revoke()` 落地（`:48`）。
- **发现的实际缺陷（P2，两处）**：
  1. `grant` 先于校验与决议：`/approval` 先 `policies.grant()`（`index.js:1707-1712`）再 `registry.resolve()`；若随后被拒（409），授权已写入而用户看到"失败"。范围仍是用户确认的那个精确操作，不构成越权，但回执与安全状态不一致。最小修复是把 grant 移到决定成功之后。
  2. **`ask-once` 模式下的范围放大**（红队发现，本文件已独立核实）：任何非 reject 的 `/approval` 决定都会调 `rememberAllowed()` 写入 `lastAllowAt`（`index.js:1725`、`239-243`）；在 `approval.mode='ask-once'` 时 `approvalAutoAllows()` 于默认 30 分钟窗口内对**任意** unenforced-write escalation 直接放行（`index.js:511-514`，`return null` + `auditEvent('approval.auto_allowed_mode')`）。而气泡按钮文案是"始终允许**此操作**…"（`companion-presentation.mjs:583`），与真实行为冲突。默认模式是 `ask-each`（`index.js:226`），本机真实配置也是 `ask-each`（本轮 UAT 读取的非敏感字段），因此不是默认路径问题；但选择 ask-once 的用户会得到比文案更宽的授权。
- **不是 P0**：没有"未经确认的持续授权"——两步确认 + 精确操作哈希 + 令牌鉴权三者都在。

**结论：KEEP（当前唯一持久授权通道，有确认与撤销）+ P2 顺序缺陷。**

## 4. 审批气泡双写者（A4）

- 真正的写者只有一个：`presentation` 的 show/hide 调用（`apps/desktop/src/pet-runtime.ts:493-498`），payload 来自 snapshot 投影。`experience`（onboarding）写的是同一 bubble 窗口，但那是引导层，不是审批状态的第二权威。
- **可达缺陷（P1）**：`show` 在 `this.experience?.state().onboarding` 为真时直接 return（`pet-runtime.ts:495`）。如果用户把引导页留着不完成、同时从主窗口发起有副作用的任务，审批气泡会被抑制；审批 120s 超时后以 `timeout` 取消（`interactions.mjs:133`），任务被阻塞。后果是**丢审批/任务卡住**，不是未授权执行——超时结算为拒绝。
- **可达条件**：需要"引导未完成 + 已配置 Provider + 正在执行工具调用"三者同时成立，正常首启路径（未配置 Provider）不满足。
- UI 本地状态（未提交草稿、气泡可见性）属于允许的展示状态，不构成第二权威。

**结论：P1（核心体验：丢审批导致任务被阻塞），非 P0（无授权后果）。** 独立红队复核给出了同一根因的更强证据：`applyKernelSnapshot` 先 `presentation.applySnapshot`（`pet-runtime.ts:766`）后 `experience.sync`（`:777`），而 `publish()` 在调用 `show` 之前就写入 `visible/lastPayloadKey`（`companion-presentation.mjs:484-493`），被门控吞掉的 `show` 因此被缓存、后续同内容快照永久跳过；legacy 路径顺序相反（`:864`）。红队把"安全轴"定级为 P2，本文件按"产品可用性轴"定级 P1，两者不矛盾：没有任何授权后果。可达路径包括任务运行中从菜单触发"重新引导（气泡内）"。

## 5. TTS 播报双状态机（A5）

- 真实音频归属 Pipecat/VoiceWorker（`product/voice-worker-src/dsh_bridge.py` 的 playback 执行与 `playback.stop`）；Host 的 `playback` 由 assistant 文本流驱动（`lib/conversation-service.mjs:1038-1063`），是投影而非控制器。
- "停止播报"与"停止任务"是两条命令：`playback.stop` 与 `control.cancel-task`；UI 文案明确「停止播报不会停止任务；需要取消时请选择「停止任务」」（`apps/desktop/src/pet-runtime.ts:293,301`），且取消需要目标与官方确认（`control.cancel-task` 回执文案 `pet-runtime.ts:83-98`）。
- 已知残余：Host 可能在音频仍在播放时显示 idle（文本流先结束），状态保真度问题，不会导致停止错误对象。
- 未发现"两个相互竞争的播放控制器"。

**结论：P2 / DEFERRED（状态保真度）。** 红队复核确认三条危害（错误停止任务、重复播放、业务卡死）均无可达调用链：worker 只接受 media 命令且从不发 `cancel-task`，`playback.stop` 不触发取消；重复播放被 playbackId/commandId/seq 三重去重挡住；`playback.state` 没有业务消费者。真实分歧只剩"文本结束早于音频结束"的尾音窗口，需要运行时测量。

## 6. 定级汇总

| 编号 | 问题 | 定级 | 依据 | 本轮处理 |
|---|---|---|---|---|
| A2 | `/approval` 降级 fallback 无 revision/回执 | P2 | 仅 registry 初始化失败时可达；单次结算、session 绑定、非法决定拒绝，已实测 | 保持，登记 0.0.2 |
| A3 | `always-allow` 仅在 legacy 端点 | P2 | 令牌鉴权 + 两步确认 + 精确操作哈希 + 可撤销；缺陷是 grant 早于决定，且 `ask-once` 模式下 30 分钟窗口放大（非默认模式） | 保持，登记 0.0.2 |
| A4 | 引导期抑制审批气泡 | P1 | 需三条件同时成立；后果是超时拒绝（fail-closed），非越权 | 保持，登记 0.0.2 |
| A5 | Host 播报投影与真实音频不同步 | P2 | 投影层，不是竞争控制器；停止播报与停止任务分离 | 保持，DEFERRED |
| — | 可达的 revision 绕过 | 无 | 健康 Host 中 `REVISION_MISMATCH` 生效；缺失 revision 由 revision-scoped option id 兜底 | — |
| — | 未经确认的持续授权 | 无 | 两步确认 + 精确哈希 + 撤销面板 | — |
| — | 过期请求误批准 | 无 | 超时/过期结算为取消；stale revision 被拒 | — |
| — | 重复副作用 | 无 | `finish()` 单次结算；矩阵第 2/3 项实测 `officialCalls=1/2` | — |

## 7. 本轮新增测试

`nisse/packages/host-integration/tests/approval-security.test.mjs` —— 6 项，全 PASS：

1. 非当前 revision（0/2/99）被 `REVISION_MISMATCH` 拒绝，`officialCalls=0`，真实请求仍 pending。
2. 重复点击同一审批只结算一次（第二次不能翻转结果）。
3. 两个并发审批不交叉结算，各自拿到自己的结果。
4. 无 registry 降级路径：外来 session 不能结算；dispose 失败关闭。
5. 降级路径：非法决定抛错、二次作答返回 false、payload 只结算一次。
6. 省略 revision 不会重新引入标签/位置解释：approval 兼容路径单次结算；问题的 `selected:['上海']` 与 `selected:['0']` 均被拒，`officialCalls=0`。

回归：`node --test nisse/packages/host-integration/tests/*.test.mjs` → **248/248 pass, 0 fail**。

## 8. 剩余风险

- 降级路径（registry 初始化失败）没有持久回执，Host 重启后该次决定不可审计到命令级别；审计事件仍写入 `auditEvent`。
- A4 的可达性只在真机人工路径下才能完全排除；本轮结论基于静态可达性分析 + 首次启动不满足前提。
- 未覆盖：真实 DSH 主窗口作为第二 answerer 与桌宠抢答的物理竞速（需要两个窗口真人操作），保持 `BLOCKED-EXTERNAL`，与交付清单一致。

## 9. 独立红队复核对账

独立复核见 [APPROVAL-REDTEAM-NOTES.md](APPROVAL-REDTEAM-NOTES.md)（另一执行者，只读，基线同为 `36199bda`）。四点对账：

| 项 | 本文件 | 红队 | 最终 |
|---|---|---|---|
| 气泡双写 | P1（可用性轴） | P2（安全轴，机制更精确：`visible/lastPayloadKey` 缓存 + `applyKernelSnapshot` 顺序） | **P1 可用性 / 无安全后果**，机制按红队证据记录 |
| `/approval` fallback | P2（降级路径缺回执） | DEFERRED / 对已交付调用链不可达（registry 在 listen 前构造、mirror→registry 同步、过期先撤 mirror） | **不可达（已交付调用链）；降级语义保留并已由新增测试钉住** |
| `always-allow` | P2（grant 先写后校验） | P2 + 新发现 `ask-once` 30 分钟放大 | **P2（两处）** |
| TTS 双状态机 | P2 | 三条危害均不可达，仅尾音窗口 | **P2 / DEFERRED** |

红队未能验证的 8 项已列在其文件 §"未能验证的事项与判定性实验"，本文件不重复；其中第 1、3、4、5 项的判定性实验需要修改源码或注入故障，按本轮冻结原则不做。

一致结论：**四项均非 P0，0.0.1 不因审批系统阻断；本轮不改产品源码。**
