# ask-once 授权边界治理（0.0.1 处置：fail-closed 停用）

基线：`c36cc316`；处置提交 `078d0ba7d0`；处理后的候选身份见 [ARTIFACT-IDENTITY.md](ARTIFACT-IDENTITY.md)。

## 1. 原始授权范围（修复前）

`config.json` 的 `approval.mode` 支持 `never-ask` / `ask-once` / `ask-before-acting` / `ask-each`。`ask-once` 的语义是"一次授权 N 分钟"。真实实现：

1. `/approval` 任意**非 reject** 决定（包括普通的"允许一次"）都会调用 `rememberAllowed()` 写 `{lastAllowAt}`（`lib/index.js`，`approval-state.json`，0600）。
2. `approvalAutoAllows()` 在 `mode==='ask-once'` 且 `now - lastAllowAt < onceMinutes*60000` 时返回窗口开启。
3. 窗口开启时，`decideProductApproval({... askOnceWindowOpen:true})` 对**任意**带 `sandbox_permissions` 的 escalation 直接返回 `allowed-once`（`approval-decision.mjs` 的 `ONCE_MODES` 分支）。
4. pre-execute guard（`lib/index.js` 的 unenforced-write 路径）也有同源的 `mode === 'ask-once' && autoAllows()` 自动放行。

因此真实授权范围是 **"窗口内任意提权"**，而气泡按钮文案是 **"始终允许此操作…"**（`product/pet/src/companion-presentation.mjs:583`）。两者不一致，且窗口由一次普通确认就能打开。默认模式是 `ask-each`，本机真实配置也是 `ask-each`，所以不是默认路径问题，但确实是一个可避免的宽泛授权入口。

精确授权另有独立机制：`policies.grant(operation)` 的键是 `sha256({toolName,cwd,arguments})`（`lib/approval-policies.mjs:12-15`），文件 0600、原子 rename、可撤销（`DELETE /policies?id=…`，桌宠右键面板）。也就是说 `ask-once` 与精确 grant 在能力上重叠，而前者更宽。

## 2. 0.0.1 处置：fail-closed 停用（不保留宽泛入口）

在不重写审批架构的前提下，选择任务书允许的最小降级方案：

| 改动 | 文件 | 效果 |
|---|---|---|
| 新增 `effectiveApprovalMode(stored)` 与 `ASK_ONCE_UNAVAILABLE_REASON` | `nisse/packages/host-integration/lib/approval-decision.mjs` | 存储的 `ask-once` **在读取时**解析为 `ask-each`，保留 `requested` 与不可用原因；其它模式不变；未知值仍归 `ask-each`。**不重写用户的存储值** |
| 决策策略删除时间窗口放行分支 | 同上 | 任何模式都不会因为"时间窗口开着"而自动批准；未知/停用模式一律 `ask`（交给人） |
| guard 与 answerer 不再消费窗口 | `lib/index.js` | `approvalAutoAllows()` 只剩 `never-ask`（其语义是拒绝）；answerer 不再传 `askOnceWindowOpen` |
| `/health.agent.approval` 暴露有效模式 | `lib/index.js`（`approvalSettings()` 被 health 直接投影） | 返回 `mode`（有效）、`requested`（存储）、`unavailable:true` + 原因，便于 UI/诊断 |
| 设置页选项禁用并说明 | `apps/desktop/src/bot-settings-page.ts` | "一次授权 N 分钟（0.0.1 暂不可用）"不可选，附原因与替代方案（精确 grant）；时长输入禁用并说明当前不生效；单选显示按**有效**模式勾选 |

保留项（未删数据、未删兼容）：

- 存储的 `approval.mode='ask-once'` 原样保留（不静默改配置）。
- 历史 grant 数据（`approval-grants.json`）与 `approval-state.json` 保留，继续被读取/展示；只是不再被解释为授权。
- `rememberAllowed()` 仍记录最后一次允许时间用于诊断，但没有代码把它当授权使用（注释已写明）。
- legacy `/approval` 的 exact-grant 路径保留，既有授权仍有效、仍可撤销。

## 3. 验收矩阵（任务书 B4）

| 场景 | 结果 | 依据 |
|---|---|---|
| ask-each 普通操作 | 正常审批 | `sandbox-approval-decision.test.mjs`：`ask-each` → `ask/prompt` |
| ask-each 拒绝 | 不执行 | 既有 `smoke-host.mjs` 与 `UAT-APPROVAL` 真机拒绝路径（文件未生成） |
| ask-once 非授权范围 | **不允许静默放行** | 单测：`mode:'ask-once'` + 窗口开启（旧调用方仍传 `askOnceWindowOpen:true`）→ `ask`，不会 `allowed-once` |
| ask-once 精确授权 | 只允许指定范围 | 精确 grant 单测：同 tool/cwd/arguments 命中；改参数或 cwd 不再命中 |
| 30 分钟到期 | 授权失效 | 时间窗口路径已删除，到期与否都不影响；精确 grant 不受时间影响 |
| revoke | 立即失效 | `createApprovalPolicies.revoke` 单测 + 既有撤销路径 |
| 重复授权 | 不产生额外扩大 | `grant()` 对相同 key 返回既有规则；`/approval` 幂等由 registry 保证 |
| legacy endpoint 不得绕过 | 保留 `/approval`，但不再有窗口绕过；仍需 Bearer 令牌 | `index.js` 路由鉴权 + 决策策略 |
| 并发 escalation 不串线 | 每个请求独立决策 | `approval-security.test.mjs`（两个并发审批不交叉） |
| 拒绝二次确认不产生 grant | 拒绝路径不写 grant | `index.js`：grant 只在 `always-allow` + `confirmExact` 分支 |

服务端还需要说明的一点：**`confirmExact` 仍然是客户端断言**，Host 没有"二次确认界面确实呈现给人类"的证据。这是既有设计的边界（loopback + 同用户令牌信任模型），不是本轮引入；已作为 P2 登记 0.0.2（见 [REMAINING-ISSUES.md](REMAINING-ISSUES.md)）。

## 4. 测试结果

`node --test nisse/packages/host-integration/tests/*.test.mjs` → **250/250 pass**，其中：

- `sandbox-approval-decision.test.mjs` 11 项：新增"任何模式都不会因为时间窗口开启而放行"、"存储 ask-once 按 ask-each 执行并给出原因且保留 requested"、"其它模式不变"。
- 旧的"ask-once auto-allows inside window"断言按新安全规则改写（行为变更，测试随行为走）。

## 5. 结论

**ask-once 在 0.0.1 不存在未受限的宽泛授权入口。** 默认与用户实际配置（`ask-each`）行为不变；选择过 `ask-once` 的用户会看到选项被禁用并得到解释，精确 per-operation grant 仍然可用。把时间窗口恢复成"精确范围"的完整设计留给 0.0.2，届时须同时提供作用域测试与 UI 一致性证据。
