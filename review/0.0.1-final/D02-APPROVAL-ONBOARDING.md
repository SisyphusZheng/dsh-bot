# D-02 审批气泡在引导期被抑制（根因、修复与验证）

对象：0.0.1 候选。审计基线 `c36cc316`（旧产物构建源码 `884fdb12`）；修复提交 `078d0ba7d0`，随后重建候选（新身份见 [ARTIFACT-IDENTITY.md](ARTIFACT-IDENTITY.md)）。

## 1. 真实行为（修复前）

追踪链路：DSH 官方 approval/request → `createInteractionMirror.ask()`（`nisse/packages/host-integration/lib/interactions.mjs:93-160`）登记 pending 并 `emit('approval.request')` → v2 snapshot store → 桌宠轮询 `/v2/snapshot` → `ProductPet.applyKernelSnapshot()`（`apps/desktop/src/pet-runtime.ts`）→ `presentation.applySnapshot()` → `publish()` → `show(payload)` → `bubble.show()`。

关键代码：

- `apps/desktop/src/pet-runtime.ts`（修复前）：`show: (payload) => { if (this.experience?.state().onboarding) return; ... }`，`hide` 同样受 onboarding 门控。
- `product/pet/src/companion-presentation.mjs:484-493`：`publish()` 在调用 `show` **之前**就写入 `visible = true` 与 `lastPayloadKey = key`，因此被门控吞掉的 `show` 会被缓存，后续相同 payload 直接 `return`。
- `applyKernelSnapshot()`（修复前）：先 `presentation.applySnapshot(body)`，后 `experience.sync(compat)`；而 `experience` 的 `pending` 只有在 `sync()` 之后才更新，`onboarding = !pending && progress && !completed` 也才随之变化。
- legacy 路径顺序相反（先 `experience.sync` 再 `presentation.sync`），所以该缺陷只在 v2 投影下成立。

结论（逐条回答任务书 A1）：

| 问题 | 答案 |
|---|---|
| 审批事件是否被丢弃 | **否**。官方请求、mirror pending、registry 记录、v2 snapshot 都存在，审批权威状态完好 |
| 是否只是暂时不显示 | 是，但"暂时"= 直到 payload 变化或审批过期；由于 `visible/lastPayloadKey` 已缓存，后续同内容快照不会重绘 |
| 引导结束后是否重新投影 | **不保证**。`experience.sync()` 只在 `was && !pending`（pending 消失）时触发 `render()`；引导结束时 pending 仍在，不会触发重绘 |
| 是否存在超时而无法处理 | **是**。120 s 产品审批超时（`interactions.mjs:32,133`）后以 `timeout` 结算，官方得到取消，工具不执行，任务被阻塞 |
| 用户是否会误认为 Agent 卡住 | 会。桌宠无审批气泡，只剩原生通知兜底（`desktop-attention.mjs`），点击只是打开主窗口，而该审批已被 bridge answerer 抢走 |
| 是否重复出现审批气泡 | 否（没有重复投影） |
| 是否可能把旧审批展示成新审批 | 否。UI action 按 `requestId` 绑定，且 registry 有 revision 校验 |

因此判定：**审批不是"安全旁路"，而是可真实丢失（fail-closed → 任务被取消/阻塞）的可用性缺陷**，与历史 P1 定级一致。

## 2. 修复（最小差异）

新增 `apps/desktop/src/bubble-visibility.ts` 两个纯函数，把"气泡归属"变成可测规则：

- `onboardingOwnsBubble(onboarding, blockingInteraction)`：只有**没有** pending approval/question 时，引导层才拥有气泡。
- `presentationMayHideBubble(onboarding, showingInteraction)`：引导期间，只有当气泡正在展示交互时才允许收起（避免用户已回答的请求继续挂在气泡上）。

`pet-runtime.ts` 改动（约 10 行）：

- `show`：用 `presentation.state().waiting`（本次快照的 pending 状态）判定 `blockingInteraction`；被引导层抑制时不再吞掉审批。
- `hide`：按 `presentationMayHideBubble` 决定，并在收起时清空 `bubbleShowsInteraction`。
- 新增私有字段 `bubbleShowsInteraction` 记录气泡当前是否展示交互。

没有改动：DSH 权威审批、mirror/registry 生命周期、revision 校验、UI 批准路径、超时策略、事件协议。没有新增第二套审批状态。

## 3. 测试

`apps/desktop/tests/bubble-visibility.spec.ts`（4 项，全 PASS，已纳入 `verify-local.sh`）：

1. 归属规则真值表（4 组）。
2. 收起规则真值表（4 组）。
3. **回归复现**：用真实 `createCompanionPresentation` + 旧门控（只看 onboarding）→ 待审批 payload 被吞掉，`show` 未收到请求。
4. **修复验证**：同一输入改用 `onboardingOwnsBubble` → payload 被展示，`requestId` 为待审批请求。

测试矩阵（任务书 A3）对照：

| 场景 | 覆盖方式 | 结果 |
|---|---|---|
| 引导开始前产生审批 | 规则测试 + 既有 `presentation.test.mjs` | PASS（引导未激活时不受影响） |
| 引导期间产生审批 | 回归测试 3/4 | 修复后展示 |
| 引导结束恢复展示 | 修复后无需等待引导结束即可展示 | 不再依赖重绘 |
| 引导期间多个审批 | 归属规则只看"是否有 pending"，不区分数量；registry 侧多审批不交叉已由 `approval-security.test.mjs` 覆盖 | PASS |
| 旧 revision | `interaction-registry.test.mjs`、`approval-security.test.mjs` | 拒绝（`REVISION_MISMATCH`） |
| 重复点击 | `approval-security.test.mjs` | 只结算一次 |
| 用户关闭气泡不代表批准 | 既有 `presentation.test.mjs`（关闭不发决定） | PASS |
| Worker 重启 | 既有 `f1-host-restart-unknown.spec.ts`、`round2-unknown-ux.spec.ts` | 按 unknown 处理，不重放 |
| 审批超时 | 既有 `interactions.test.mjs` + 120 s 策略未改 | 显示过期，不自动批准 |

## 4. 最终定级

- **修复前：P1（可用性）** —— 审批可丢失并导致任务被取消/阻塞；无授权后果。
- **修复后：已解决（P3 残余）** —— 唯一残余是"引导期间审批气泡出现后、引导层其它内容可能被暂时覆盖"的观感问题，不影响审批正确性；不再阻塞 0.0.1。

## 5. 未验证项

- 真机复现"任务运行中从菜单触发重新引导 + escalation 审批"（需要真人操作菜单与真实审批）。本轮以纯逻辑回归复现同一路径，未做真机。该场景仍列在人工验收清单（[UAT-DESKTOP.md](UAT-DESKTOP.md)）。
