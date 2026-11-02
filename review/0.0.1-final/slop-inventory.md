# dsh-bot 0.0.1 Slop Inventory（Phase 0 审计）

**审计基线**：分支 `work/0.0.1-release`，HEAD `7bb579554f0ece319d6e77e916feafa147ae06c2` = `origin/main`。本清单描述 **HEAD 提交态**；审计过程中他人在共享工作树并发产生了未提交修改（见 §0 注记），不计入本基线。

**任务书依据**：`/Users/zhengzhi/Downloads/dsh-bot-0.0.1-completion-architecture-cleanup-taskbook-v1.0.md` §3（S1–S6）与 §6.4。当前事实只以 `product/CURRENT-STATUS.md` 为准。

**方法**（全部只读）：`git ls-files` / `git diff 1f81c047fc48fa190a683e469daa699857e9afe8 HEAD`（上游 rc.3 基线）区分产品新增与上游代码；`rg -uu -w` 全仓符号计数（排除 `node_modules`、`.mvv-build`、`.git`、`review/`，并避开构建产物目录）；工作树状态复核；文档门禁只读复跑 `scripts/verify-repository-references.ts` 与 `scripts/verify-translation-pairing.ts`。未运行 build / install / 测试。

**判定规则**：删除类（REMOVE/MERGE 中的删行）需要 ≥2 条独立证据（静态调用点 + 动态加载/配置/打包/CI 引用检查）；只有 1 条证据的一律 DEFER 并写明缺什么。行号以 HEAD 为准，未核实行号的不写。

## 0. 基线注记（影响解读，先读）

- 审计期间共享工作树出现他人在途修改（非本审计产物）：`apps/desktop/src/main.ts`、`nisse/packages/host-integration/lib/index.js`、`nisse/packages/host-integration/lib/conversation-service.mjs` 被修改，并新增未跟踪文件 `nisse/packages/host-integration/lib/identity.mjs`、`apps/desktop/src/product-identity.ts`、`apps/desktop/tests/product-identity.spec.ts`、`nisse/packages/host-integration/tests/identity.test.mjs`。该在途改动正好落在本清单 **S2-01**（版本硬编码回退）上；本清单按 HEAD 提交态记录问题，并注明"修复在途"。
- `apps/desktop/resources/pet/*` 等生成资源在审计中途被他人的构建命令生成（`.gitignore` 覆盖、未跟踪），不计入"已提交产物"。
- 本清单不含删除动作；`review/`、`.agent/` 中的历史证据按任务书"历史证据不得篡改"处理。

## 1. 汇总计数

| 类别 | 发现 | REMOVE | MERGE | REFACTOR | KEEP | DEFER |
|---|---:|---:|---:|---:|---:|---:|
| S1 死代码 | 15 | 2 | 0 | 11 | 0 | 2 |
| S2 重复实现 | 12 | 0 | 7 | 3 | 0 | 2 |
| S3 无效兼容层 | 8 | 0 | 0 | 0 | 5 | 3 |
| S4 依赖与构建 | 12 | 2 | 0 | 3 | 3 | 4 |
| S5 测试 | 8 | 0 | 0 | 2 | 4 | 2 |
| S6 文档 | 11 | 0 | 3 | 5 | 1 | 2 |
| **合计** | **66** | **4** | **10** | **24** | **13** | **15** |

## 2. S1 死代码

计数口径：`rg -uu -w <symbol>` 全仓出现次数（含声明行本身）。计数 = 1 表示除声明外无任何引用（含测试、脚本、文档、配置）。

| ID | 类别 | 路径 (:line) | 无用性证据 | 分类 | 删除风险 | 删除前验证 |
|---|---|---|---|---|---|---|
| S1-01 | S1 | `product/pet/src/activity-bubble.mjs:15,149,159` | `ACTIVITY_HOLD_MS`、`activityEndsTurn`、`activityClickThrough` 计数均=1；模块被 `companion-presentation.mjs:71` 只导入另外两个符号 | REFACTOR（删导出，留模块） | 低；模块仍被宿主使用 | 确认 `pet-view`/资源副本无字符串式访问（`import()` 命名空间 + 方括号访问全仓为 0） |
| S1-02 | S1 | `product/pet/src/bubble-window.mjs:44` | `ORB_BUBBLE_MAX_LINES` 计数=1；同一模块的几何逻辑已被 `pet-runtime.ts:477` 动态导入的其他导出覆盖 | REFACTOR | 低 | 同上；`apps/desktop/resources/pet` 生成副本中亦无引用 |
| S1-03 | S1 | `product/pet/src/desktop-surface-layout.mjs:42,144` | `desktopOrbAnchorFromPanel`、`desktopSurfaceLayout` 计数均=1（`desktopSurfaceSize` 等另有消费者） | REFACTOR | 低 | 确认 `pet-runtime.ts:450-565` 动态导入列表不取这两个名字 |
| S1-04 | S1 | `product/pet/src/voice-input.mjs:155,175,195,202,213,353,366,379` | 8 个导出（`talkKeyDescription`/`talkGestureCommand`/`globalFallbackNext`/`micButtonState`/`voiceStatusBubble`/`recognizingInputBubble`/`sentInputBubble`/`isRecognizingBubble`）计数均=1 | REFACTOR | 低 | 该模块被 `build-pet-client.mjs:48` 原样复制到资源目录；需确认资源侧调用方未按名取用（当前全仓无引用） |
| S1-05 | S1 | `product/pet/src/pause-on-input.mjs:153,160,169` | `pauseOnInputEnabled`/`pausedBubble`/`pauseFailedBubble` 计数均=1 | REFACTOR | 低 | `pet-runtime.ts:563` 动态导入该模块，需确认导入结构只取在用符号 |
| S1-06 | S1 | `product/pet/src/i18n.mjs:252,286` | `localizeDesktopError`、`localizeDesktopDocument` 计数均=1；同文件其他本地化函数在用 | REFACTOR | 低 | 资源副本由 `build-pet-client.mjs:48` 复制；确认 `i18n.mjs` 的默认导出契约不含这两个函数 |
| S1-07 | S1 | `product/pet/src/onboarding.mjs:801,808`；`product/pet/src/skin-store.mjs:37` | `onboardingResumeLabel`/`shouldAutoStart`/`skinsDirectory` 计数均=1 | REFACTOR | 低 | `onboarding`/`skin-store` 均由 `pet-runtime.ts` 动态导入或资源复制，确认按名取用集合 |
| S1-08 | S1 | `product/pet/src/sprite-orb.js:84,88,96` | `spriteAnimationForEvent`/`spriteAnimationEventForGatewayEvent`/`spriteAnimationForOrbState` 计数均=1（`sprite-orb.js` 被 `DesktopSpriteOrb.jsx:9` 使用，但只取 `spritePlaybackSelection`/`resolveAnimations`/`spriteGeometry`，见 `product/pet/tests/presentation.test.mjs:4`） | REFACTOR | 低 | 该文件经 esbuild 打进 `voice-client.js`；确认打包入口无二次导出 |
| S1-09 | S1 | `product/pet/src/companion-presentation.mjs:289`；`product/pet/src/wake-word/keyword-phrase.mjs:21009` | `legacyRequestShape`、`sanitizeWakeWordPhrase` 计数均=1 | REFACTOR | 中（后者 21k 行数据文件的导出删行需重跑唤醒词测试） | 跑 `product/pet/tests/*.test.mjs` 与 `smoke-wake-word.mjs` |
| S1-10 | S1 | `nisse/packages/host-integration/lib/contracts.mjs:162,212`；`nisse/packages/host-integration/lib/cancel-routing.mjs:63` | `approvalDecision`、`assertEpoch`、`cancelKindOfCommand` 计数均=1；`assertEpoch` 与同文件 `:106` 的内联 epoch 校验重复；`STALE_HOST_EPOCH` 在 `cancel-routing.mjs:179`、`contracts.mjs:106` 已有实现 | REFACTOR | 中（`assertEpoch` 是安全语义 helper，删前需确认无外部 bundle 引用） | `smoke-host.mjs` 与 kernel 测试通过；确认 Host 不通过包名对外导出这些符号（`package.json` exports 仅 `.`/`./client`） |
| S1-11 | S1 | `nisse/packages/host-integration/lib/contracts.mjs:16-24` 等 | `KERNEL_VERSION`、`COMMAND_SOURCES`、`EVENT_SOURCES`、`TURN_STATES`、`INTERACTION_STATES`、`QUEUE_ITEM_STATUSES`、`DRAFT_STATUSES` 计数均=1（协议词汇表） | DEFER | 低但语义损失：删掉后协议词汇只剩散落字符串 | 需要 Lead 决定"协议词汇以代码导出形式保留"是否为刻意契约文档；本审计无法从调用点判定 |
| S1-12 | S1 | `product/tools/verify-bubble-placement.mjs`（全文件） | 全仓唯一引用是历史文档 `review/0.0.1-mac-voice-approval-2026-10-29/STATUS.zh.md`；不在 `product/tools/verify-local.sh`、`Makefile`、`package.json`、`.github/workflows`、任何 `accept-*.sh`/`*.mjs` 中 | REMOVE（或移入 `review/`） | 低；被 `accept-native-beta2.mjs` 的 C4 几何检查与 `native-inspect.mjs` 的窗口帧检查取代 | 在私密证据区/Lead 个人脚本中检索文件名（仓库外引用无法静态证明） |
| S1-13 | S1 | `product/tools/closure-f1-final-run.sh`（全文件） | `rg -uu -F` 全仓除自身外 0 引用；脚本头自述是一次性 "Lead's 2nd-ping protocol"，输出目录 `.agent/evidence/closure-2026-10-31` 在库内不存在 | REMOVE（或移入 `review/`） | 低；只影响一次性复跑便利性 | 同上：确认 Lead 本地仍不需要该一次性 harness |
| S1-14 | S1 | `apps/desktop/src/bot-settings-model.ts:44`；`apps/desktop/src/bot-providers.ts:408` | `BOT_APPROVAL_MODES`、`resolveVoiceDefaults` 计数均=1（模块其余导出在用） | REFACTOR | 低 | 确认 `bot-settings-page.ts`/`bot-config-server.ts` 不通过命名空间对象取用 |
| S1-15 | S1 | `.agent/`（180 个跟踪文件，6.5 MB；如 `.agent/versions.json`、`.agent/docs/**`、`.agent/m4/**`、`.agent/evidence/**`） | 当前事实文档只引用其中 1 个文件（`product/CURRENT-STATUS.md:148` 引用 `.agent/docs/MVP-ACCEPTANCE-0.1.md`）；其余 m3/m4/m5 证据与 2026-10 的 M4 报告已不在任何当前流程中消费 | DEFER | 高（属历史证据，任务书 §3.1 要求历史不得为整洁而篡改） | 需要 Lead 决定归档策略（移出仓库 vs 保留）；不得直接删 |

## 3. S2 重复实现

| ID | 类别 | 路径 (:line) | 重复证据 | 分类 | 风险 | 验证 |
|---|---|---|---|---|---|---|
| S2-01 | S2 | `nisse/packages/host-integration/lib/index.js:390,1449`；`nisse/packages/host-integration/lib/conversation-service.mjs:1328`（HEAD 态） | HEAD 生产代码中 3 处硬编码 `'0.0.1-beta2'` 与 3 处 `'0.2.1-rc.3'` 回退；权威版本在 `product/versions.json`，Desktop 已通过 `NISSE_*_VERSION` 注入（`apps/desktop/src/product-identity.ts` 在途新增）。`index.js:1449` 的 `host.epoch` 记录绕过同文件 `:390` 的 provider，直接写死两个字面量 | MERGE（收敛到单一 identity provider） | 中：版本回退值会随下一次发版静默漂移，并写入持久 `host.epoch` 事件 | **修复在途**（工作树已新增 `lib/identity.mjs` 并改写 3 处）；验证：`host.epoch` 在无 env 时记 `unknown` 且 `snapshot`/`health` 一致 |
| S2-02 | S2 | `.agent/versions.json` | 与 `product/versions.json` 重复维护产品身份：自称 `product.version=0.0.1-beta`（实际 beta2）、`forkBaseTag=dsh-v0.2.1-rc.2`（实际 rc.3）、`source.repository=$HOME/projects/dsh-bot`；唯一消费者是 `.github/workflows/rc3-upgrade-candidate.yml:83,92` | MERGE（唯一权威改为 `product/versions.json`） | 中：删除需同步改造/退役该 workflow | 见 S4-11：若 rc.3 升级演练 workflow 退役，则本文件零消费者，可整体删除 |
| S2-03 | S2 | `product/versions.json`（`wakeWord` 段）；`product/pet/src/wake-word/model-manager.mjs:17-22` | 唤醒模型 name/url/sha256/文件表在两处各写一份；当前值一致，但无任何门禁做相等校验（`gate-map.mjs:120` 只匹配 wake 文本，`dev-doctor` 不读 `wakeWord` 段） | MERGE（生成或单侧引用） | 低 | 加一条 equality 检查（可在 `product/tools/tests` 里）后再删任一侧 |
| S2-04 | S2 | `product/versions.json`（`voice`/`voiceClient` 段）；`apps/desktop/package.json`（`@pipecat-ai/client-js:1.14.0`、`@pipecat-ai/small-webrtc-transport:1.11.0`） | 同一组 Pipecat 版本在版本清单与依赖清单各写一次（`voiceClient.pnpmLockSha256` 另写一份 lock 摘要）；`dev-doctor.mjs:580` 只校验 voice `lockSha256`，不校验客户端版本 | DEFER | 中 | 先补 `voiceClient` 版本/锁一致性校验（gate 或 dev-doctor），再讨论合并 |
| S2-05 | S2 | `apps/desktop/scripts/build-pet-client.mjs:48,54`；`product/tools/check-built-resources.mjs:10-11`；`.gitignore:68-108` | 同一份"pet 源文件 → 资源目录"映射维护 3 遍（复制清单 21 条、校验清单 20+ 条、忽略清单 20+ 条）；新增模块必须三处同改，否则静默漏拷/漏校验 | MERGE（单一 manifest，构建与校验同源生成） | 低 | 用现有 `check-built-resources.mjs` 反向比对三份清单，确认当前一致后抽取 |
| S2-06 | S2 | `product/voice-worker-src/voice_errors.py:15-40`；`product/pet/src/voice-input.mjs:276-352` | 语音错误的 user-facing 中文摘要/动作文案在 Python 与 JS 各存一份；`voice-input.mjs:275` 注释自认 "Worker-side classification (voice_errors.py) and the local transport fallback share these actionable copies" | MERGE（单一文案源，跨语言生成或由 worker 下发） | 中：文案分叉会造成同一错误两种措辞 | 先由 worker 统一下发 `summary/action`，再删 JS 副本；跑 `test_voice_errors.py` 与 `voice-diagnostics.test.mjs` |
| S2-07 | S2 | `product/pet/src/voice-input.mjs:268`（`classifyVoiceError`）；`product/voice-worker-src/voice_errors.py:11`（`KINDS`） | 两套错误分类器：Python `KINDS=(proxy,network,auth,quota,permission,host,provider,unknown)`，JS 正则分类器输出 `proxy/quota/missing_key/unsupported/auth/model/network/unknown`；类别不完全对齐且都叫 classify | MERGE（保留 worker 侧为主，桌面只做降级映射） | 中 | 对齐类别词表并补跨语言一致性测试后合并 |
| S2-08 | S2 | `apps/desktop/src/memory-runtime.ts:39-49`；`apps/desktop/src/host-process.ts:209,296`；`product/pet/src/voice-worker-supervisor.mjs:200` | 3 套进程终止实现（进程组 kill / `child.kill('SIGTERM')` / SIGTERM→SIGKILL 升级）服务同一产品；各自超时与平台分支不同 | MERGE（一个受测的 product process-kill 工具） | 中：涉及退出清理与描述符回收（CURRENT-STATUS G10 PASS） | 先抽公共函数并跑 `host-process.spec.ts`、`smoke-host.mjs`、voice 生命周期测试；不可在无回归下直接删 |
| S2-09 | S2 | `apps/desktop/src/pet-runtime.ts:738-752,780-790` | `probeKernel` 与 `refreshKernelSnapshot` 各自完整重复 "请求 `/v2/snapshot` → 校验 `schema==='snapshot@1'` → `applyKernelSnapshot`" 流程 | REFACTOR | 低 | 合并后跑 `pet-runtime.spec.ts`、`f1-projection-ordering.spec.ts` |
| S2-10 | S2 | `apps/desktop/src/bot-settings-model.ts:44`；`nisse/packages/host-integration/lib/approval-decision.mjs:21` | 同一审批模式词表 `['ask-each','ask-before-acting','ask-once','never-ask']` 在 Desktop 与 Host 各定义一次；无共享 schema | REFACTOR（单一 wire 词表模块） | 低-中：审批语义不一致会导致两个界面批准不同操作（CURRENT-STATUS F1 承诺） | 需补跨进程词表一致性测试；删除前确认不属于"跨语言 wire 常量"刻意重复 |
| S2-11 | S2 | `apps/desktop/tests/development-project.spec.ts:38`；`product/tools/smoke-pet-ui.mjs:59`；`nisse/packages/host-integration/tests/*.test.mjs`（多处 `productVersion: () => '0.0.1-beta2'`） | 版本字面量在测试/冒烟夹具中再复制 6+ 处，与 `product/versions.json` 无关联；发版需手改 | REFACTOR（夹具从 `versions.json` 读取） | 低 | 改为读取 `product/versions.json` 后重跑对应测试 |
| S2-12 | S2 | `nisse/packages/host-integration/lib/contracts.mjs:17`；`nisse/packages/host-integration/lib/snapshot.mjs:12-25`；`apps/desktop/src/pet-runtime.ts:746,786`；`product/pet/src/companion-presentation.mjs:233-239` | `snapshot@1` 的结构知识散落 4 个模块（Host 生产、Desktop 校验、pet 投影、文档注释），无共享 schema/类型 | DEFER | 中：属 wire 契约，收敛需要跨进程 schema 方案 | 需架构决策（是否引入共享 JSON schema / 生成类型）；本轮不做 |

### 3.1 `0.0.1-beta2` 全量清单（19 个文件命中，逐条判定）

`rg -rn "0\.0\.1-beta2"`（排除 `node_modules`/`.mvv-build`/`review`/`.git`）共命中 19 个文件。按性质拆分如下；**只有第 9、10 组是真重复/真硬编码，其余是权威源、历史文档或测试夹具**。

| 组 | 文件 (:line) | 性质 | 判定 |
|---|---|---|---|
| A 权威源 | `product/versions.json:4`；`apps/desktop/package.json:4`（`upstream-allowlist.json:15` 登记） | 产品版本唯一权威 + 桌面包版本；两者本就应相等且被 `dev-doctor` 校验 | KEEP |
| B 当前事实入口 | `product/CURRENT-STATUS.md:13,32,34,38,46,223,224` | 状态索引自身记录的版本/产物名，属其职责 | KEEP |
| C 文档重复 | `README.md:15`、`README.zh.md:15`；`docs/roadmap/README.zh.md:11,26`；`README-MVP.zh.md:3` | 重复维护当前版本事实（见 S6-05/S6-06/S6-11） | MERGE / REFACTOR |
| D 登记元数据 | `product/upstream-allowlist.json:15,145` | allowlist 的 reason/测试期望字符串，随版本升级需手改；不构成运行期事实 | REFACTOR（低优先） |
| E **生产硬编码回退** | `nisse/packages/host-integration/lib/index.js:390,1449`；`nisse/packages/host-integration/lib/conversation-service.mjs:1328`（HEAD 态） | **真重复**：权威在 `product/versions.json`，Desktop 已注入 `NISSE_PRODUCT_VERSION`；`:1449` 还绕过同文件 provider 写死 `host.epoch` | MERGE（S2-01，修复在途） |
| F 生产构建字符串 | `product/tools/build-macos.sh:32` | 产物文件名 `dsh-bot-0.0.1-beta2-mac-arm64-unsigned.dmg` 写死在打包脚本里；发版需手改且与 `product/versions.json` 无关联 | MERGE（从 `versions.json` 读） |
| G 冒烟夹具 | `product/tools/smoke-pet-ui.mjs:59` | 冒烟输入的 identity 字面量 | REFACTOR（S2-11） |
| H 测试夹具 | `nisse/packages/host-integration/tests/round2-unknown-ux.test.mjs:28`、`kernel.test.mjs:163`、`conversation-service.test.mjs:16`、`s2-cancel-command.test.mjs:21`；`apps/desktop/tests/development-project.spec.ts:38`；`product/tools/tests/dev-doctor.test.mjs:83`（分支名 `work/0.0.1-beta2`） | 测试替身/断言输入，与生产实现无关 | REFACTOR（改为派生）或 KEEP（纯夹具） |
| I 外部夹具 | `product/voice-worker-src/fixtures/media_fixture.py:180`（`0.0.1-beta2-fixture`） | 显式带 `-fixture` 后缀的媒体夹具 | KEEP |

同一模式的 Runtime 版本硬编码：生产代码只有 `lib/index.js:391`、`lib/conversation-service.mjs:1329` 两处 `'0.2.1-rc.3'` 回退（随 S2-01 一并消失）；其余命中是 `product/versions.json`（权威）、上游各 `packages/*/package.json`（权威）、`UPSTREAM.txt`、验收脚本与测试夹具。

## 4. S3 无效兼容层

| ID | 类别 | 路径 (:line) | 证据 | 分类 | 风险 | 验证 |
|---|---|---|---|---|---|---|
| S3-01 | S3 | `apps/desktop/src/pet-runtime.ts:200-203,742-760,846-930` | `mode:'legacy'` 整条迁移桥：仅在 `/v2/snapshot` 返回 404/非 2xx/非法 JSON/schema 不符时触发；Desktop 与 Host Integration 同包发布（`nisse/packages/host-integration` 由同一 app 装载），正常安装无法出现旧 Host。`pollLegacy`/`dispatchLegacyCall`/`legacyEventOf`/`legacyOptionLabel` 只被该分支调用 | DEFER（不是零风险可删项） | 高：删错会丢失"Host 未就绪/版本错配"时的降级体验；且 `pet-runtime.spec.ts` 有"不请求 legacy 路径"断言 | 需要产品决策 + 一次真实 Host 早期启动/版本错配演练；确认 `kernel.legacy_fallback` 在生产日志中从未出现（审计环境无该日志，UNVERIFIED） |
| S3-02 | S3 | `product/pet/src/companion-presentation.mjs:312-330` 及 `sync()`/`syncTaskState()` legacy 投影 | 注释自述 "Legacy migration bridge only: populated by the old REST surface until /v2/snapshot exists"；与 S3-01 同一降级路径 | DEFER | 高（与 S3-01 同生共死） | 与 S3-01 一并决策；单独删除会让 legacy 模式的投影退化为空 |
| S3-03 | S3 | `nisse/packages/host-integration/lib/index.js:1534,1693,1725,1729,1874`（`/task-state`、`/approval`、`/interactions`、`/questions/answer`、`/events`） | 这些 v1 REST 端点主要服务 legacy 降级路径，但**仍有真实消费者**：`product/tools/smoke-host.mjs:140,156,174,210,328` 在用 `/task-state`、`/task/recovery`、`/interactions`、`/policies`、`/events` | KEEP（现役工具链依赖） | — | 若日后移除 legacy 桥，必须同步迁移 `smoke-host.mjs` 与 `accept-native-beta2.mjs` 的端点断言 |
| S3-04 | S3 | `nisse/packages/host-integration/lib/cancel-routing.mjs:278`；`lib/index.js:1784` | `legacyCancelRequest` 仍被生产路由与 `tests/s2-cancel-routing.test.mjs:388-397` 使用；CURRENT-STATUS §4.1 的 S2 结论（旧客户端 400 `CANCEL_TARGET_REQUIRED` + `upgrade` 提示）就建立在这条路径上 | KEEP（有意的兼容策略） | — | 若产品决定彻底要求新客户端，删除需同时更新 S2 验收与文档 |
| S3-05 | S3 | `product/pet/src/legacy-preferences.mjs`；消费者 `product/pet/src/experience-runtime.mjs:11` | 一次性旧宠物偏好迁移（`readLegacyPet`），有真实消费者且升级安装需要 | KEEP | — | 若产品确认不再支持旧安装升级，可随升级策略一起退役 |
| S3-06 | S3 | `apps/desktop/src/bot-providers.ts:127` | 旧 voice provider 拼写的规范化（存盘配置迁移） | KEEP | — | 需要存在旧 config.json 的升级用例才能判定为死代码；当前判定为现役迁移 |
| S3-07 | S3 | `apps/desktop/src/bot-runtime.ts:181,320` | `legacyFullAccessManagedBlock` 处理旧 `danger-full-access` 受管块；CURRENT-STATUS §4.1 记录了端到端迁移验证 | KEEP（有端到端证据的安全迁移） | — | 保留；删除等于放弃旧配置收口 |
| S3-08 | S3 | `product/voice-worker-src/capture_policy.py:53` | 存在 `return "legacy"` 分支，语义（旧采集模式）与消费者未能在本审计静态确认 | DEFER | 中 | 追踪 `capture_policy` 返回值在 `voice_worker`/`server.py` 的消费路径并跑 `test_capture_policy.py` |

## 5. S4 依赖与构建 Slop

| ID | 类别 | 路径 (:line) | 证据 | 分类 | 风险 | 验证 |
|---|---|---|---|---|---|---|
| S4-01 | S4 | `nisse/packages/host-integration/lib/`（14 个 `.mjs` + `index.js`，共 15 个手写模块、10,187 行、504 KB） | 手写的 ship 源码放在 `lib/`；`.gitignore:7 lib/` 命中（`git check-ignore -v --no-index` → `.gitignore:7:lib/`），因此 15 个文件是 **force-add** 进库的；`tsdown.config.ts` 只构建 `src/client/index.js` → `lib/client.js`，**没有任何构建步骤生成 `lib/*.mjs`**；`package.json` 的 `main`/`exports` 指向 `lib/` | REFACTOR（源码移到 `src/`，构建产物留 `lib/`） | 低-中（纯搬迁，但影响 `main`/exports/测试路径/打包） | 搬迁后跑 `node --test nisse/packages/host-integration/tests/*.test.mjs` + `host-client-bundle.spec.ts` + `smoke-host.mjs`；确认 `git add` 不再需要 `-f` |
| S4-02 | S4 | `.gitignore:7` vs 被跟踪的 `nisse/packages/host-integration/lib/*.mjs` | 同一目录既被忽略又被跟踪：新文件默认不会进 `git add`，是"静默漏提交"的结构性隐患；与 S4-01 同一根因 | REFACTOR（随 S4-01 一起收敛） | 低 | 同上；另确认 `lib/client.js`/`lib/client.js.map`（已显式 ignore，见 `.gitignore:75-76`）仍被忽略 |
| S4-03 | S4 | `product/pet/src/wake-word/keyword-phrase.mjs`（21,015 行 / 192 KB） | 文件头自述拼音数据由 `pypinyin` 生成后内置；库内**没有生成脚本**（`rg` 只找到复制与消费者，无 generator）；生成物直接入库，无校验和、无再生成步骤 | DEFER | 中：删不掉（离线唤醒运行时需要），但需要可复现性 | 补一次生成脚本 + sha 校验，或至少记录生成命令与来源版本；确认不得删除（运行时/资源复制/测试都在用） |
| S4-04 | S4 | `apps/desktop/resources/pet/*`（含 `voice-client.js`、`bubble-markdown.js`、20+ `.mjs`、`wake-word/`） | 全部由 `apps/desktop/scripts/build-pet-client.mjs` 生成、`.gitignore` 覆盖；审计时工作树中存在但未跟踪（他人构建产物） | KEEP（生成物，必需） | — | 不得入库；`check-built-resources.mjs` 负责构建后校验 |
| S4-05 | S4 | `product/voice-worker-src/__pycache__/*.pyc` | 工作树存在的 Python 字节码缓存；被忽略规则覆盖，属过期缓存残留 | REMOVE（清理动作，非代码删除） | 极低 | 仅 `rm -rf`；已确认未入库（`git ls-files` 无 `.pyc`） |
| S4-06 | S4 | `package.json`（devDependencies `extract-zip ^2.0.1`）；`apps/desktop/package.json`（dependencies `extract-zip ^2.0.1`）；`pnpm-workspace.yaml:18` | 同一依赖在根 devDeps 与 desktop 生产 deps 各声明一次；生产侧确有必要（`product/pet/src/skin-store.mjs:203` 运行时 `require('extract-zip')` 导入皮肤），故不是"未使用依赖"，而是重复声明 | DEFER | 低 | 需要确认 pnpm workspace 提升后 desktop 打包解析路径；确认前不改 |
| S4-07 | S4 | `.agent/`（180 文件 / 6.5 MB） | 产品开发期的 agent 证据/报告目录整体入库；不参与构建、不打包（electron-builder 输入不含它），但让仓库体积与检索噪声显著增加 | DEFER（与 S1-15 同一对象，历史策略待定） | 中 | 需 Lead 决定归档出库方式；不得自行删 |
| S4-08 | S4 | `apps/desktop/package.json:4` | 版本 `0.0.1-beta2` 与上游包族 `0.2.1-rc.3` 不一致，但已在 `product/upstream-allowlist.json:15` 显式登记理由 | KEEP（有意分歧，已登记） | — | 不得"顺手改回" |
| S4-09 | S4 | `product/versions.json`（`voice`/`voiceClient` 的版本与 `lockSha256`）；`product/voice-worker-src/requirements-macos.lock`、`product/memory/requirements-macos.lock` | 只有 voice `lockSha256` 被 `dev-doctor.mjs:580` 与 memory 锁被 `gate-map.mjs:376` 校验；`voiceClient.pnpmLockSha256`、pipecat/python 版本号无校验 | DEFER | 低 | 需要先建校验再谈删/并；当前记为 UNVERIFIED（是否存在外部校验脚本未知） |
| S4-10 | S4 | `apps/desktop/lib/**`、`tsconfig.host.tsbuildinfo` 等 | 工作树存在构建产物，但 `git ls-files` 中 0 条（`.gitignore` 已覆盖 `lib/`、`*.tsbuildinfo`、`dist/`） | KEEP（未入库） | — | 无须动作；确认 `git status` 不显示它们 |
| S4-11 | S4 | `.github/workflows/rc3-upgrade-candidate.yml` | 一次性 rc.2→rc.3 升级演练：`on.push.branches` 指向不存在的 `fix/safety-config-and-rc3-preflight-20261025`（`git branch -a` 无此分支），仅剩 `workflow_dispatch`；升级早已完成（`6e6bb79342 chore(runtime): vendor-sync DSH 0.2.1-rc.3`），且 CURRENT-STATUS 记录 Runtime 冻结 rc.3 | REMOVE（退役该 workflow） | 低；失去手动升级预演入口 | 确认 CI 不再需要该排练；删除后 `.agent/versions.json`（S2-02）失去唯一消费者 |
| S4-12 | S4 | `.github/workflows/dsh-bot-regression.yml:3-10` | 与 S4-11 相同的死分支 push 触发器；`pull_request.paths` 触发仍有效，但监听路径只覆盖 4 个 desktop 文件，与产品测试面不匹配 | REFACTOR（修触发器/扩大 paths 或并入统一入口） | 低 | 用一次 PR 演练确认触发；与 Lead 的 Actions 策略（LOCAL-0.0.1 记录"不消耗 Actions"）对齐 |

## 6. S5 测试 Slop

| ID | 类别 | 路径 (:line) | 证据 | 分类 | 风险 | 验证 |
|---|---|---|---|---|---|---|
| S5-01 | S5 | `product/tools/verify-local.sh`（vitest spec 列表行）vs `apps/desktop/tests/` | HEAD 有 173 个 `*.spec.ts` + 1 个 `*.spec.tsx`；verify-local 列出 **31 个 desktop spec**（23 个产品新增 + 7 个产品改过的上游 spec + `host-process.spec.ts`）+ 4 个上游 spec。**结论：产品自有的 23 个新增 spec 与 7 个改过的 spec 一个都不缺**；"173 vs 31" 的差额 142 个是上游自有测试，由上游门禁负责 | KEEP（不存在"产品测试被遗漏"） | — | 该结论应写入 Phase 0 记录，避免后续按错误前提补测试 |
| S5-02 | S5 | `apps/desktop/tests/preload-menu.client.spec.ts:3-4`；`apps/desktop/tests/welcome-renderer.client.spec.tsx:5-9`；另有 `locale.spec.ts`、`tray.spec.ts`、`directory-picker.spec.ts`、`preload-theme.client.spec.ts`、`preload-windows.client.spec.ts`、`preload-platform.client.spec.ts` | 这些上游 spec 直接覆盖**被产品改过的** `src/ipc.ts`、`src/locale.ts`、`src/tray.ts`、`src/welcome-api.ts`，但都不在 verify-local 列表；产品改了源文件却没有对应门禁回归 | REFACTOR（加入 verify-local，或写明上游门禁已覆盖的理由） | 低（属覆盖缺口，非错误测试） | 逐个跑通后再加入；注意 `product-identity.spec.ts`（在途新增）也需登记进 verify-local |
| S5-03 | S5 | `apps/desktop/tests/f1-m2-memory-e2e.spec.ts:181`；`apps/desktop/tests/round2-remember-path.spec.ts:163`；`apps/desktop/tests/sandbox-write-effects.spec.ts:331` | 3 个 `describe.skipIf`：前两个在无外部 Hindsight/环境变量时**静默跳过**，verify-local 仍打印 PASS；`sandbox-write-effects` 的 seatbelt 分支在非 macOS/受限环境静默跳过（S1 证据路径）。CURRENT-STATUS §4.2 只点名 `f1-m2` | DEFER | 中：skip 隐藏"本轮未验证" | 让 verify-local 对 skip 计数并写入证据（或对未设置 env 判 FAIL/BLOCKED），先做可观测性再谈删改 |
| S5-04 | S5 | `apps/desktop/tests/__snapshots__/preload-menu.client.spec.ts.snap` | 快照的唯一宿主 spec（`preload-menu.client.spec.ts`）不在产品门禁内 → 快照事实上无人校验；产品改了 `src/preload-menu.ts` 的依赖面（`ipc.ts`） | DEFER | 低 | 随 S5-02 一起纳入门禁后，快照即被校验；届时再判是否过期 |
| S5-05 | S5 | `apps/desktop/tests/development-project.spec.ts:38` | 断言写死 `expect(product.version).toBe('0.0.1-beta2')`，与 S2-11 同源；测试复制版本事实而非校验来源 | REFACTOR | 低 | 改为从 `product/versions.json` 派生后重跑 |
| S5-06 | S5 | `product/pet/tests/*.test.mjs`（16）、`nisse/packages/host-integration/tests/*.test.mjs`（16）、`product/tools/tests/*.test.mjs`（7）、`product/voice-worker-src/test_*.py`（9） | verify-local 用三条 glob + `unittest discover` 自动纳入全部 48 个产品测试文件，无遗漏；`product/tools/tests/expected/*` 夹具被消费 | KEEP | — | 新增测试自动被覆盖，无需清单维护 |
| S5-07 | S5 | `product/tools/smoke-wake-word.mjs`、`smoke-host-browser.mjs`、`smoke-voice.mjs`、`smoke-pet-ui.mjs`、`smoke-host.mjs` | 逐个数断言：2 / 4 / 5 / 51 / 106 处（`assert`/`throw`），无"只打印不断言"的冒烟脚本；`smoke-host-browser` 由 `smoke-host.mjs:119` 动态导入 | KEEP | — | — |
| S5-08 | S5 | `apps/desktop/tests/beta2-host-kernel.spec.ts`、`mvp-closure.spec.ts`、`dsh-bot-regressions.spec.ts` | 以 Mock Provider 验证 Host kernel 行为，证据级别在文件头与 CURRENT-STATUS §4 明确标注；真实 Provider 仍 `BLOCKED-EXTERNAL`，不是"只测 Mock 冒充产品路径" | KEEP | — | — |

## 7. S6 文档 Slop

| ID | 类别 | 路径 (:line) | 证据 | 分类 | 风险 | 验证 |
|---|---|---|---|---|---|---|
| S6-01 | S6 | `docs/decisions/agent-integration.zh.md`；`docs/roadmap/0.0.1.zh.md`、`0.0.2.zh.md`、`0.0.3.zh.md`、`0.0.4.zh.md`、`1.0.zh.md`、`LOCAL-0.0.1.zh.md`、`README.zh.md`；`review/voice-task-lifecycle-2026-10-27/README.zh.md` | 只读复跑 `scripts/verify-translation-pairing.ts` → exit 1：恰为这 9 处 "incomplete pair"（缺英文对与 `.i18n.yaml`），与 CURRENT-STATUS 记录的 9 处一致 | MERGE（补英文对 + `.i18n.yaml`，或按 `docs/i18n` 契约把纯历史文档纳入排除清单） | 中：补 9 篇英文成本高；排除清单需架构决策 | 先定策略（补译 vs 排除）；补译必须走 `--write` 记录，不可手改哈希 |
| S6-02 | S6 | `docs/user/guide/network-proxy.i18n.yaml`（2 个 section）；`packages/util/http-proxy/README.i18n.yaml`（1 个 section） | 同一门禁报 "out of sync"：产品修改了 `docs/user/guide/network-proxy.md|.zh.md` 与 `packages/util/http-proxy/README.md|.zh.md`（`git diff 上游→HEAD` 均为 M），但没有重录 `.i18n.yaml` 记录 → 上游文件被产品改坏 | REFACTOR（`verify-translation-pairing.ts --write` 重录） | 低 | 重录后该门禁只剩 S6-01 的 9 处 |
| S6-03 | S6 | 分布：`review/`（112 条 / 54 文件）、`product/CURRENT-STATUS.md`（47）、`product/versions.json`（3）、`.agent/docs/reports/**`（21）、`docs/roadmap/**`（10，含 `baseline.json` 6、`acceptance-0.0.1.json` 2）、`.github/workflows/rc3-upgrade-candidate.yml`（2）、`python/`（1）、`apps/desktop/resources/pet/THIRD_PARTY_NOTICES.txt`（1）、`UPSTREAM.txt`（1） | 只读复跑 `scripts/verify-repository-references.ts` → exit 1，**198 条 commit-hash 命中（已剔除本轮新建的 `review/0.0.1-final/*` 28 条）**；根因是产品文档规范要求记录提交身份，与上游"维护文件禁止引用 commit"规则冲突 | DEFER（需 Lead/上游策略决定，CURRENT-STATUS 已记为 KNOWN-DEVIATION） | 高：删 SHA 会破坏身份可追溯（CURRENT-STATUS 明令不得为过门禁删身份） | 采用 `round2/GATE-DEVIATION-PROPOSAL.md` 的 A/B/C 方案之一，或对 `review/`、状态索引做明确规则适配 |
| S6-04 | S6 | `product/CURRENT-STATUS.md:12-13` | §0 称默认分支 `main = f873a44abee0…`、修复分支 `work/0.0.1-closure-final`"与 main 同一提交"；实测 `git rev-parse origin/main` = `7bb579554f…`（f873a44 是其祖先，落后 3 个提交），`work/0.0.1-closure-final` = `5d8acc678e…`，当前审计分支 `work/0.0.1-release` 未记录 | REFACTOR（更新 §0 身份行） | 低 | 以 `git rev-parse` 为准重写 §0；保留历史段不动 |
| S6-05 | S6 | `README.md:15`、`README.zh.md:15` | 两文再写一遍"当前 `0.0.1-beta2`、当前开发分支 `work/0.0.1-closure-final`"，与 CURRENT-STATUS 头部"只在本文件维护 SHA/日期"的自我约束相悖，且分支名已过期（实际 `work/0.0.1-release`） | MERGE（只留链接，不复制状态/分支名） | 低 | 改完跑 `product/tools/verify-product-docs.mjs`（含 md-links） |
| S6-06 | S6 | `docs/roadmap/README.zh.md:11,26` | 重复当前产品版本 `0.0.1-beta2` 与开发线状态；同页又声称"以 CURRENT-STATUS 为准" | MERGE（版本事实收敛到 CURRENT-STATUS） | 低 | 同上 |
| S6-07 | S6 | `.agent/docs/MVP-ACCEPTANCE-0.1.md`、`MVP-V0.1-DECISION.md`、`PRODUCT-DIRECTION-2026-10-23.md`、`V0.1-GOLDEN-PATH.md`、`UPSTREAM-SYNC.md`；`.agent/docs/reports/raw/*.json`（14 个）、`reports/upstream-check-*.json`（多个） | 2026-10 的过期任务书与一次性 raw 报告；除 `CURRENT-STATUS.md:148` 链接 1 个外无当前消费者；属 S1-15 同一归档对象 | DEFER（历史归档策略待定） | 中 | 与 S1-15 一并由 Lead 决定；不得无授权删除 |
| S6-08 | S6 | `review/`（176 跟踪文件 / 5.5 MB，54 个文件含 commit 引用） | 历史验收记录，任务书 §3.1 与 CURRENT-STATUS §0 要求保留原样；其中重复的 `STATUS.zh.md`/`RESULTS.json` 属历史事实而非"重复维护的当前事实" | KEEP（历史证据） | — | 不得为清 slop 而删；仅 S6-03 的策略适配可能改变其收录方式 |
| S6-09 | S6 | `product/CURRENT-STATUS.md:50,52` | 引用 `.agent/evidence/closure-2026-10-31/attempt1-launchservices-fail/`，该路径在仓库中**不存在**（`ls` 报 No such file；证据已于 2026-11-02 归档出库） | REFACTOR（标注"已归档/不在库内"或改为私密区索引） | 低 | 确认私密证据区仍保有该日志后再改写链接 |
| S6-10 | S6 | `product/CURRENT-STATUS.md:3,15-17` vs `:32-52` | 头部称 §1–§9 为历史快照，但正文仍出现"仅本地、未推送""仓库仍私有""未打 tag"等与 §0 公开发布矛盾的事实；读者无法从单段判断哪些是当前态 | REFACTOR（把历史段移入 `review/` 或加显著历史标记） | 低-中（改动权威状态文件需 Lead 复核） | 只搬不删；搬后 `verify-product-docs.mjs` 与 md-links 必须仍 PASS |
| S6-11 | S6 | `README-MVP.zh.md:3` | 已标注"历史文档（beta1 时代）冻结"，但同段又写"当前版本为 `0.0.1-beta2`"——历史文档内嵌当前事实，版本再升级即过期 | REFACTOR（删除该句中的版本值，只留 CURRENT-STATUS 链接） | 低 | 改后需保持 zh-only 现状（该文件未被配对门禁点名，改动不引入新偏差） |

## 8. 收缩/合并候选（按 value ÷ risk 排序）

| # | 候选 | 动作 | 价值 | 风险 | 备注 |
|---|---|---|---|---|---|
| 1 | S2-01 版本硬编码回退（3 处 / 2 文件） | MERGE → 单一 `productIdentity()` | 高（身份漂移 + 持久事件污染） | 低（修复已在途） | 跟进在途 `identity.mjs` 落地并补 gate |
| 2 | S2-05 pet 资源映射三份清单（构建/校验/.gitignore） | MERGE → 单一 manifest | 高（漏拷/漏校验是静默失败） | 低 | 先做三清单一致性比对 |
| 3 | S2-02 + S4-11 `.agent/versions.json` + rc.3 升级 workflow | REMOVE（workflow 退役 → 文件失去唯一消费者） | 中高（消除过期身份副本与死 CI） | 低-中 | 两件事必须同批，单删任一都会留悬空引用 |
| 4 | S2-06/S2-07 语音错误文案与分类器（JS/Python 双份） | MERGE | 高（同一错误两种措辞/分类） | 中（跨语言） | 先由 worker 统一下发文案 |
| 5 | S2-03 唤醒模型资源表（versions.json vs model-manager.mjs） | MERGE | 中（当前一致但无门禁，模型升级时易漂移） | 低 | 补 equality 测试后可单侧删除 |
| 6 | S1-12/S1-13 两个 orphan 工具（`verify-bubble-placement.mjs`、`closure-f1-final-run.sh`） | REMOVE（或移入 `review/`） | 中（减少一次性入口被误当现役工具） | 低 | 需确认仓库外无引用 |
| 7 | S2-08 进程终止 3 套实现 | MERGE | 中（退出/描述符清理是 G10 门禁） | 中 | 必须在 `host-process.spec.ts` + `smoke-host.mjs` 回归下做 |
| 8 | S2-10 审批模式词表（Desktop/Host 各一份） | REFACTOR → 单一定义 | 中（F1"两个界面不会批准不同操作"的地基） | 中 | 需跨进程词表一致性测试 |
| 9 | S1-01…S1-08 的 26 个 pet 死导出 | REFACTOR（删除导出面，保留模块） | 中（缩小公开面、降低误用） | 低 | 逐模块小批提交，跑 `product/pet/tests` |
| 10 | S6-02 两个 i18n 记录失同步 | REFACTOR（`--write` 重录） | 中（当前门禁 FAIL 中唯一低成本可修项） | 低 | 修完翻译门禁只剩 S6-01 的 9 处 |
| 11 | S4-01/S4-02 `lib/` 源码位于被忽略路径 | REFACTOR（搬去 `src/`） | 中（消除 force-add 隐患） | 中（影响 main/exports/测试/打包） | 单独一个 PR，附全量回归 |

## 9. do NOT delete（看起来无用但可达）

1. `nisse/packages/host-integration/lib/*.mjs`（15 个）——这是运行时真源：`package.json` `main`/`exports` 指向它，`cordis.patch.yml` 以插件名 `nisse-host-integration` 动态装载；文件位于被忽略的 `lib/` 只是布局缺陷，不是死文件。
2. `apps/desktop/resources/pet/**`（生成副本、`.gitignore` 覆盖）——`apps/desktop/src/pet-runtime.ts:450,477,485,501,533,543,563,1100-1130` 用 `import(pathToFileURL(...))` 按绝对路径加载；删源码副本等于运行时崩溃。
3. `product/pet/src/dev-memory-resolver.mjs`——`apps/desktop/src/memory-runtime.ts:98` 通过绝对路径动态导入，静态零 import 不代表未使用。
4. `product/tools/smoke-host-browser.mjs`——被 `product/tools/smoke-host.mjs:119` 动态 `import()`。
5. `product/tools/` 其余脚本（`accept-*.sh`、`gate-map.mjs`、`stability-beta2.mjs`、`macos-artifacts.mjs`、`native-inspect.mjs`、`find-macos-app-pid.mjs`、`wait-*-ready.mjs`、`record-macos-acceptance.mjs`、`memory-acceptance.mjs`、`desktop-web-acceptance.mjs`、`closure-m2-e2e.mjs`）——由验收脚本/测试/CI 交叉引用（本清单 S4 行已逐条列出引用方）。
6. `.agent/versions.json`——唯一消费者是 `.github/workflows/rc3-upgrade-candidate.yml:83,92`；在 workflow 退役前不可删。
7. `product/versions.json`——`dev-doctor.mjs:423-446`（身份/锁校验）、`gate-map.mjs:376`（memory lock）、`product/memory/scripts/gen-version.mjs:6`、`dev-memory-resolver.mjs:44`（workspace marker）、多篇文档共同依赖。
8. Host 的 v1 REST 端点（`/task-state`、`/interactions`、`/approval`、`/questions/answer`、`/events`、`/task/recovery`、`/policies`）——`product/tools/smoke-host.mjs` 系列真实消费；删除前必须迁移工具链（见 S3-03）。
9. `product/pet/src/wake-word/keyword-phrase.mjs`（21k 行数据）——运行时 `sherpa-detector`/`keyword-phrase` 与 `smoke-wake-word.mjs` 使用；是数据资产而非死代码。
10. `apps/desktop/tests/*.spec.ts` 中的上游自有测试（约 142 个未进 verify-local 的文件）——属上游门禁范围，不能按"产品未使用"删除。
11. `review/`（176 文件 / 5.5 MB）——冻结的历史证据；`CURRENT-STATUS.md:3` 明令不得为整洁而篡改/删除。
12. `nisse/packages/host-integration/lib/client.js`、`lib/client.js.map` 与 `apps/desktop/resources/pet/voice-client.js` 等构建产物——`.gitignore` 已覆盖、由构建生成；"找不到文件"是干净树上未构建，不是缺失。

## 10. 未验证与边界

- **UNVERIFIED**：S3-01/S3-02 legacy 桥在生产安装中是否真的从未触发——需要真实 `kernel.legacy_fallback` 日志样本；本审计只有静态可达性分析。
- **UNVERIFIED**：S4-09 中 `product/versions.json` 的 `voiceClient.*` 版本与 `pnpmLockSha256` 是否存在仓库外的校验（`gate-map.mjs`/`dev-doctor.mjs` 均未覆盖），需 Lead 确认私密验收脚本。
- **UNVERIFIED**：S1-12/S1-13 两个 orphan 工具在私密证据区或 Lead 本地脚本中是否仍被调用；仓库内证据为 0 引用。
- **UNVERIFIED**：S6-03 的 198 条命中中，`review/` 内 112 条是否全部属于"历史证据允许保留"，需按 `round2/GATE-DEVIATION-PROPOSAL.md` 与上游规则裁定。
- **方法边界**：符号计数用 `rg -uu -w`，无法覆盖"字符串拼接构造属性名"的极端动态访问；S1 各 REMOVE/REFACTOR 行已注明需要补的运行时验证。未对 builder 打包清单（`electron-builder.config.mjs` 的 files 规则）逐项核对"打包了但不需要的文件"，该项仍需 Phase 1 结合产物做一次实物检查。

## 11. 建议的 Phase 1 处理顺序（按依赖关系，不是按价值）

1. **先关在途项**：S2-01（版本 identity）确认落地后，把 S2-11 的测试/冒烟字面量一并改为从 `product/versions.json` 派生，否则下一次发版仍会新增硬编码。
2. **低成本门禁修复**：S6-02（两个 `.i18n.yaml` 重录）→ 让翻译门禁只剩 S6-01 的 9 处；随后再决定 S6-01 是补译还是按契约纳入排除清单。
3. **可立即执行的删除**：S4-05（`__pycache__` 清理）、S1-12/S1-13（两个 orphan 工具，先归档到 `review/` 再删）；S4-11（退役 rc.3 演练 workflow）与 S2-02（`.agent/versions.json`）必须同批。
4. **结构收敛（需单独立 PR + 全量回归）**：S2-05（资源映射三份清单）→ S4-01/S4-02（`lib/` 源码搬迁）→ S2-08（进程终止合并）。
5. **待决策，不要抢跑**：S3-01/S3-02（legacy 降级桥）、S6-03（提交号引用）、S1-15/S4-07（`.agent/` 归档）、S2-12（wire schema 收敛）——都需要 Lead 或产品决策，Phase 0 只登记证据。
6. **验证面补齐**：S5-02（把覆盖被改模块的上游 spec 纳入 verify-local）、S5-03（skip 可观测化），与 Phase 4 "测试与 Slop 收口"对齐。

## 12. 已检查但未发现 slop 的区域（负结论，避免重复审计）

- **上游代码本身**（`packages/**`、`apps/web`、`apps/cli`、`vendor/`、`scripts/`）：只按"上游分歧缺陷"看；本审计未发现产品侧引入的悬空上游改动，`product/tools/verify-upstream.mjs` 的 allowlist 机制（`product/upstream-allowlist.json`）覆盖了 706 个变更文件的产品意图。
- **`apps/desktop/src` 的产品新增模块**（`bot-*.ts`、`memory-runtime.ts`、`pet-runtime.ts`、`pet-voice-route.ts`、`secret-store.ts`）：除本清单 S1-14/S2-09/S3-01 登记的项外，均有明确调用方；未发现整模块无消费者。
- **产品测试入口**：`product/pet/tests`、`nisse/packages/host-integration/tests`、`product/tools/tests`、`product/voice-worker-src/test_*.py` 全部被 verify-local 的 glob/discover 自动覆盖，无"测试存在但从不运行"的文件。
- **产品依赖**：`koffi`、`sherpa-onnx-node`、`extract-zip`、`@pipecat-ai/*`、`esbuild` 均有真实引用（运行期动态 `require`/打包入口/构建脚本），未发现"未使用依赖"；`extract-zip` 的重复声明已记为 S4-06（DEFER 而非删除）。
- **产品脚本**：`product/tools/*.sh` 的语法由 verify-local 末尾的 `bash -n` 覆盖（6 个脚本）；`clean-builds.mjs`、`check-built-resources.mjs`、`gate-map.mjs` 等由验收链路消费。
- **锁文件**：`product/voice-worker-src/requirements-macos.lock` 与 `product/memory/requirements-macos.lock` 的 sha 分别由 `dev-doctor.mjs:580` 与 `gate-map.mjs:376` 校验，未发现不一致证据；`pnpm-lock.yaml` 未做逐条审计（不在本任务范围，且 `verify-local` 以 `--frozen-lockfile` 安装，本身即一致性门禁）。
- **`docs/roadmap/*.zh.md` 的过期任务书**：属已批准版本计划（CURRENT-STATUS 只把它们当历史索引），只登记 S6-01 的配对问题，不提出删除。
- **历史验收报告重复**：`review/` 中的 `STATUS.zh.md`/`RESULTS.json` 是每次验收的事实记录，不是"重复维护的当前事实"；HEAD 提交信息显示同日重复报告已清理过一轮，本审计不再提新删除项。
