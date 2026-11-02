# dsh-bot 0.0.1 issue 矩阵（Phase 0 只读审计）

审计对象：工作树 `/Users/zhengzhi/Documents/projects/dsh-bot-final`，分支 `work/0.0.1-release`，HEAD `7bb579554f0ece319d6e77e916feafa147ae06c2`（tree `4751b55f…`，= `origin/main` = `origin/work/0.0.1-closure-final`），产品 `0.0.1-beta2`，Runtime `0.2.1-rc.3`。本文件是任务书 §5 Phase 0 的 `issue-matrix.md` 交付物，只读审计，不修改任何产品文档、源码或状态文件；历史记录按原样引用，不美化、不改写。

## 0. 审计口径

- 证据标记：`[T]` = 本树 git-tracked 文件（HEAD 内容）；`[P]` = 私密区本机证据（本次只读核对了存在性与 SHA-256，不随仓库发布，路径相对 `$HOME/Documents/projects/`）；`[S]` = 历史兄弟工作树 `dsh-bot-closure @ 5d8acc678e`（只读）；`[G]` = 本次只读 git 查询结果；`[U]` = UNVERIFIED。
- 路径简写：表内 Source/证据列首次出现写全仓库相对路径，后续 `:行号` 延续同文件；`CURRENT-STATUS.md`=`product/CURRENT-STATUS.md`，`0.0.1.zh.md`=`docs/roadmap/0.0.1.zh.md`，`baseline.json`=`docs/roadmap/baseline.json`，`acceptance-0.0.1.json`=`docs/roadmap/acceptance-0.0.1.json`，`CHIEF-0.0.1.md`=`docs/roadmap/CHIEF-0.0.1.md`，`STATUS.md`=`review/0.0.1-local-acceptance/STATUS.md`，`MVP-ACCEPTANCE-0.1.md`=`.agent/docs/MVP-ACCEPTANCE-0.1.md`，`gate-map.mjs`=`product/tools/gate-map.mjs`；`[P]` 证据路径相对 `$HOME/Documents/projects/`。
- 状态词表：`PASS` / `FAIL` / `BLOCKED-ENVIRONMENT` / `BLOCKED-EXTERNAL` / `DEFERRED` / `NOT-STARTED` / `IMPLEMENTED-UNVERIFIED`（实现存在、当前 HEAD 无证据）/ `DOC-DEVIATION`（维护文档的断言与另一文档或 HEAD 事实冲突）。
- 身份锚点：`40be8ef8…` 仍存在于对象库，但**不是 HEAD 的祖先**（`git merge-base --is-ancestor` 为假），只属于清理前历史线 `5d8acc678e`；公开历史把该提交重放为 `864a85fcbb`。HEAD 相对 `40be8ef8` 有 108 个 `product/apps/nisse/packages` 文件差异：`40be8ef8..5d8acc678e` 的 8 个产品修复提交改了 30 个源码/测试文件；`5d8acc678e..HEAD` 的公开清理又把 20 个上游/产品文件改写成 `<PRIVATE-IP>` 等占位（含 2 个 shipped src：`packages/bundle/web-app/src/startup.ts`、`packages/util/http-proxy/src/policy.ts`），删除 57 个 `product/evidence/` 文件、105 个 `review/` 文件移入 `review/archive/`。
- 因此，**CURRENT-STATUS §1–§9 的 E 层证据（源码 `40be8ef8` + DMG `10db0f13`）在 HEAD 上不可复用**；HEAD 没有任何绑定产物、没有 `macos-build.json`/`gate-map.json`/验收 `RESULTS.json`，`review/0.0.1-final/` 在本文件之前只有 Phase 0 其他交付物。
- 工作树状态：审计开始时 HEAD 工作树干净；审计过程中其他 Phase 0/1 参与者开始在共享树写源码（`apps/desktop/src/bot-runtime.ts`、`main.ts`、`nisse/.../conversation-service.mjs` 等出现未提交改动）。因此本文件所有"本树证据"均指 **HEAD `7bb579554f` 的 git 内容**，不是当时的脏工作树。
- 本机现状（只读核对）：`[P]` `dsh-bot-candidates/closure-40be8ef8/` 存在且 DMG SHA-256 = `10db0f13…`、702,290,843 B，与 CURRENT-STATUS §1/§2 一致；`[P]` `voice-fixes-5d8acc67/*.dmg` = `bb75dd37…`、702,283,451 B（2026-11-02 16:13 构建，无验收记录）；`/Applications/dsh-bot.app` 仍为 `0.0.1-beta`；`/Users/zhengzhi/dsh-bot-uat/app/dsh-bot.app` 为 `0.0.1-beta2`（2026-11-02 16:10，来源提交 UNVERIFIED，无 review 绑定）。

## 1. 完整重分类表

### 1.1 V001-01 … V001-12（docs/roadmap/0.0.1.zh.md 工作项）

| ID | 历史状态 | Source | 实际含义 | HEAD 本树证据 | 重分类 | 关闭条件 | Owner |
|---|---|---|---|---|---|---|---|
| V001-01 | IMPLEMENTED；诊断/脱敏/重试云端 PASS，真实 Provider 故障注入待人工 | `[T]` `docs/roadmap/0.0.1.zh.md:13`；`review/0.0.1-local-acceptance/STATUS.md:58` | 分类、`diagId`、去 300 字截断已实现；真实 Key 故障路径未跑 | 代码与测试在树（`product/voice-worker-src/voice_errors.py` 等），HEAD 未执行 | `IMPLEMENTED-UNVERIFIED`（真实 Provider 部分 `BLOCKED-EXTERNAL`） | 重跑 `verify-local.sh`（含故障注入）+ 用户 Key 注入一次 | code → user |
| V001-02 | IMPLEMENTED；显式直连/代理夹具 PASS，真实代理矩阵待本机复验 | `[T]` `0.0.1.zh.md:14`；`STATUS.md:59` | `proxy=None` 已实现；系统 SOCKS/NO_PROXY 完整矩阵需真实 App+真实网络 | 代码在树；`apps/desktop/tests` 行为断言在树 | `IMPLEMENTED-UNVERIFIED` | HEAD 新 DMG 上复跑真实代理矩阵 | code → user |
| V001-03 | IMPLEMENTED；按组件更新 PASS | `[T]` `0.0.1.zh.md:15` | 保存只热更新受影响组件 | 代码在树；无 HEAD 记录 | `IMPLEMENTED-UNVERIFIED` | 重跑相关 vitest + 人工一次保存对照 | code |
| V001-04 | IMPLEMENTED；活跃 Provider 限定 PASS | `[T]` `0.0.1.zh.md:16` | 旧配置保留、不回显 Key | 代码在树；无 HEAD 记录 | `IMPLEMENTED-UNVERIFIED` | 同上 | code |
| V001-05 | IMPLEMENTED；真人声学 `BLOCKED-ENVIRONMENT` | `[T]` `0.0.1.zh.md:17`；`STATUS.md:61` | 欢迎语子串过滤已修；真人外放/耳机/十轮/抢话未验 | 回归测试在树；无真实声学证据 | `BLOCKED-ENVIRONMENT` | 真人十轮+回声+抢话验收（G4） | user |
| V001-06 | IMPLEMENTED；新源码原生验收 `BLOCKED-ENVIRONMENT` | `[T]` `0.0.1.zh.md:18` | 打包启动/退出/重启/记忆闭环未绑定新候选 | `[P]` `closure-40be8ef8/evidence/base-RESULTS.json` 15/15 PASS；`[S]` 日志 | `PASS`（历史候选已闭；HEAD 需新 DMG 重验） | HEAD 重建 + `accept-beta2-macos.sh` 15/15 | code（macOS） |
| V001-07 | IMPLEMENTED；收音准入/审批 PASS，真人误识别待验 | `[T]` `0.0.1.zh.md:19` | 默认 hold、常听确认已实现 | 代码在树；真实误识别未测 | `IMPLEMENTED-UNVERIFIED`（真人部分 `BLOCKED-EXTERNAL`） | 真人语音矩阵 | user |
| V001-08 | IMPLEMENTED；接口/凭据边界 PASS | `[T]` `0.0.1.zh.md:20`；`baseline.json:123-169` | 最小 health、审批 unavailable、0600 限制 | 代码在树；HEAD 未跑 | `IMPLEMENTED-UNVERIFIED` | 重跑 B2-G15 + 认证测试 | code |
| V001-09 | **DEFERRED**；Mac 旧产物盘点/清理/性能比较未执行 | `[T]` `0.0.1.zh.md:21`；`[T]` `product/CURRENT-STATUS.md:126`；`review/0.0.1-local-acceptance/performance.json` | 盘点与 4 条删除已执行；性能对照只在 `f3b593b2` 候选上测过 | `[T]` `CURRENT-STATUS.md:126`（清理完成）；`[T]` `review/.../performance.json` | `PASS`（历史）；HEAD 性能对照缺 → 剩余 `NOT-STARTED` | 新候选三次冷/热启动中位数 | code（macOS） |
| V001-10 | **BLOCKED-ENVIRONMENT**；源码已冻结、未生成新 DMG、未去 beta | `[T]` `0.0.1.zh.md:22`；`STATUS.md:66` | beta 升级被真实验收阻塞 | HEAD 仍 `0.0.1-beta2`（`[T]` `product/versions.json:4`、`apps/desktop/package.json`） | `NOT-STARTED`（无候选、无 tag/Release） | 全部 E/U 门禁后升版本再冻结 | user（授权）+ code |
| V001-11 | VERIFIED；统一入口覆盖启动用例 | `[T]` `0.0.1.zh.md:23` | 冲突：review 记录为 IN-PROGRESS、13 个失败未入口 | `[T]` `product/tools/verify-local.sh:30` 已含 `main-startup`/`welcome-startup`；`[S]` `lead-gates-r2/02-vitest.log` 544 passed | `IMPLEMENTED-UNVERIFIED`（roadmap 的 VERIFIED 属 DOC-DEVIATION） | HEAD 重跑 verify-local 全绿 | code |
| V001-12 | IMPLEMENTED；"仅工作分支推送，观察到 Actions 新增 0" | `[T]` `0.0.1.zh.md:24`；`[T]` `baseline.json:61-84` | 该结论已被撤回：延迟新增 68 条（dynamic 8 / pull_request 40 / pull_request_target 20） | 公开仓 `[G]` 有 27 个 pull ref、4 个 head；Actions 设置 `[U]` | `DOC-DEVIATION`（旧断言仍写在 roadmap 工作项） | 重查并改写 V001-12 结论；保留冻结证据 | user + environment（GitHub） |

### 1.2 G0–G12（CURRENT-STATUS §4，沿用收尾计划书 §6 编号）

| ID | 历史状态 | Source | 实际含义 | HEAD 本树证据 | 重分类 | 关闭条件 | Owner |
|---|---|---|---|---|---|---|---|
| G0 身份与构建 | PASS | `[T]` `CURRENT-STATUS.md:76` | 源码/安装包身份一致（`40be8ef8` / `10db0f13`） | 仅私密区 `[P]`；HEAD 无产物 | `DOC-DEVIATION`（对 HEAD 不成立） | HEAD 重建后重出 gate-map | code |
| G1 安装与首启 | PASS | `[T]` `:77` | 15/15 含 `native-signatures`/`first-launchservices` | 仅 `[P]` `base-RESULTS.json` 15/15；HEAD 无 | `DOC-DEVIATION`（stale PASS） | HEAD DMG 重跑 15/15 | code（macOS） |
| G2 首次配置 | BLOCKED-EXTERNAL | `[T]` `:78`；`[T]` `acceptance-0.0.1.json:97-99` | 无真实 Key 引导/错误 Key 恢复 | 无 | `BLOCKED-EXTERNAL` | 用户真 Key 走首配 | user |
| G3 文本任务 | 夹具级 PASS；真实 Provider `BLOCKED-EXTERNAL` | `[T]` `:79` | Mock Provider 通过，真实 DSH 工具终态未验 | Mock 测试在树；无真实 Provider | `BLOCKED-EXTERNAL` | 真实 Key 跑工具任务 | user |
| G4 真人语音 | BLOCKED-EXTERNAL | `[T]` `:80` | 真麦克风→ASR→DSH→TTS、十轮、回声/打断未验 | 无 | `BLOCKED-EXTERNAL` | 真人语音验收 | user |
| G5 审批安全 | 源码级 PASS；真实双窗口人工竞速 `BLOCKED-EXTERNAL` | `[T]` `:81` | Host kernel 级自动化 PASS；真实多端竞速未验 | 源码/测试在树；HEAD 未跑 | `IMPLEMENTED-UNVERIFIED`（竞速 `BLOCKED-EXTERNAL`） | 双窗口人工竞速 | user + code |
| G6 取消与恢复 | 自动化 PASS；真实 Provider `BLOCKED-EXTERNAL` | `[T]` `:82` | B2-G07/G08 夹具 PASS；活体 turn 取消未验 | 同上 | `IMPLEMENTED-UNVERIFIED`（真实 `BLOCKED-EXTERNAL`） | 真实 Provider 下取消一次 | user |
| G7 记忆体验 | 包内 PASS；真实个人库 `BLOCKED-ENVIRONMENT` | `[T]` `:83` | 隔离 bank 写入/跨会话/重启召回 PASS；个人库未碰 | `[P]` base 15/15 含 memory 阶段 | `BLOCKED-ENVIRONMENT` | 真实个人 Hindsight 库 | user + environment |
| G8 故障恢复 | 夹具级 PASS；真实故障注入 `BLOCKED-ENVIRONMENT` | `[T]` `:84` | 协议故障注入 PASS；真实丢包未验 | 无 HEAD 记录 | `BLOCKED-ENVIRONMENT`（真实故障注入部分） | 真实网络故障注入 | environment |
| G9 原生交互 | **DEFERRED** | `[T]` `:85` | TCC/物理穿透/Spaces/多屏 | 无 | `DEFERRED` | 用户实机 + 多屏硬件 | user + environment |
| G10 退出重启 | PASS | `[T]` `:86` | descriptor/子进程清理 | `[P]` base `first/restart-shutdown` PASS | `IMPLEMENTED-UNVERIFIED` | HEAD 重跑 | code（macOS） |
| G11 复测稳定 | PASS | `[T]` `:87`；`[P]` `native/summary.json` | 同一 DMG 三轮 3/3 首启成功 | 仅私密区 | `IMPLEMENTED-UNVERIFIED` | HEAD DMG 三轮 | code（macOS） |
| G12 日常试用 | **NOT-STARTED** | `[T]` `:88` | 作者连续使用 + 3–5 名用户一周试用 | 无 | `NOT-STARTED` | 试用记录与指标分母 | user |

### 1.3 B2-G01 … B2-G18（gate-map，automated evidence level）

说明：18 项自动化均为 PASS（`[T]` `CURRENT-STATUS.md:48,93`；`[P]` `native/gate-map.json` summary `pass:18, fail:0`），但全部绑定 `40be8ef8`，HEAD 无 `gate-map.json`，故自动化一律降为 `IMPLEMENTED-UNVERIFIED`；人工边界沿用 gate-map 的 16×ENV / 8×EXT / 1×DEFERRED。

| ID | 历史状态 | Source | 实际含义 | HEAD 本树证据 | 重分类 | 关闭条件 | Owner |
|---|---|---|---|---|---|---|---|
| B2-G01 | PASS(auto) + `BLOCKED-EXTERNAL` | `[T]` `product/tools/gate-map.mjs:136`；`[P]` `gate-map.json` | 单次审批恰好一次；真实 provider 授权未验 | gate-map 脚本在树；记录不在树 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-EXTERNAL` | HEAD 重跑 + 真 Key | code + user |
| B2-G02 | PASS(auto) + `BLOCKED-ENVIRONMENT` | `:137` | 控制/工作分流；真人声学未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-ENVIRONMENT` | 真人语音 | user |
| B2-G03 | PASS(auto) + `BLOCKED-EXTERNAL` | `:138` | 选项版本/重排/多选；真实交互流未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-EXTERNAL` | 真 Key | user |
| B2-G04 | PASS(auto) + `BLOCKED-EXTERNAL` | `:139` | 长任务中审批/提问/停止保持响应；真实长任务未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-EXTERNAL` | 真 Key | user |
| B2-G05 | PASS(auto) + `BLOCKED-ENVIRONMENT` | `:140` | hold/toggle/always 夹具；真人未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-ENVIRONMENT` | 真人 | user |
| B2-G06 | PASS(auto) + `BLOCKED-EXTERNAL` | `:141` | 队列满/编辑/过期；真实会话切换未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-EXTERNAL` | 真 Key | user |
| B2-G07 | PASS(auto) + `BLOCKED-EXTERNAL` | `:142` | 停播/停录音/停任务分域；活体取消未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-EXTERNAL` | 真 Key | user |
| B2-G08 | PASS(auto) + `BLOCKED-EXTERNAL` | `:143` | 重连/重启不重放；真实 provider 重连未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-EXTERNAL` | 真 Key | user |
| B2-G09 | PASS(auto) + `BLOCKED-ENVIRONMENT` | `:144` | snapshot/event 顺序/缺口；真实丢包未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-ENVIRONMENT` | 真实网络注入 | environment |
| B2-G10 | PASS(auto) + `BLOCKED-EXTERNAL` | `:145` | 主窗口建/取消任务；真实 provider turn 未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-EXTERNAL` | 真 Key | user |
| B2-G11 | PASS(auto) | `:146` | 旧定时器不隐藏新请求 | 同上 | `IMPLEMENTED-UNVERIFIED` | HEAD 重跑 | code |
| B2-G12 | PASS(auto) + `BLOCKED-ENVIRONMENT` | `:147` | 按钮/键盘/Markdown/布局；物理指针/IME 未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-ENVIRONMENT` | 用户物理交互 | user |
| B2-G13 | PASS(auto) + 4×`BLOCKED-ENVIRONMENT` | `:148`；`[P]` `gate-map.json` boundaries | 气泡首显/层级/焦点/边缘几何；多屏与其它 App 全屏未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-ENVIRONMENT` | 多屏/全屏人工 | user + environment |
| B2-G14 | PASS(auto) + 4×`BLOCKED-ENVIRONMENT` | `:152` | dev-doctor 诊断；TCC 按契约保持 UNKNOWN | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-ENVIRONMENT` | TCC 人工授权 | user |
| B2-G15 | PASS(auto) | `:153` | 凭据/鉴权/Origin/日志脱敏 | 同上 | `IMPLEMENTED-UNVERIFIED` | HEAD 重跑 | code |
| B2-G16 | PASS(auto) + `BLOCKED-ENVIRONMENT` | `:154` | 隔离 Hindsight 写入/重启召回；真实个人库未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-ENVIRONMENT` | 用户真实库 | user |
| B2-G17 | PASS(auto) + `DEFERRED` | `:155` | 安装/启动/资源/身份；Developer ID/公证延期 | 同上 | `IMPLEMENTED-UNVERIFIED` + `DEFERRED` | 签名属 R 层 0.1.0 | external |
| B2-G18 | PASS(auto) + 3×ENV + 1×EXT | `:156` | 同一 DMG 三轮首启成功；真人十轮/多屏/全屏/真 provider 未验 | 同上 | `IMPLEMENTED-UNVERIFIED` + `BLOCKED-*` | HEAD 三轮 + 人工 | code + user |

### 1.4 S1 / S2 / S3 / F1（源码级收尾门禁）

| ID | 历史状态 | Source | 实际含义 | HEAD 本树证据 | 重分类 | 关闭条件 | Owner |
|---|---|---|---|---|---|---|---|
| S1 默认权限与越界审批 | PASS（源码级） | `[T]` `CURRENT-STATUS.md:89,97`；`[S]` `round2/s1/INDEX.md` | 只覆盖 fs/bash 工具族；MCP 终端/CUA/PTC `run_code` 未覆盖；`ptc-runtime/workflow` 20/20 端到端已测 | `[T]` `apps/desktop/tests/sandbox-*.spec.ts`、`nisse/.../sandbox-guard.mjs` 在树 | `IMPLEMENTED-UNVERIFIED`（`sandbox-guard.mjs` HEAD 已改动） | HEAD 重跑 S1 套件 | code |
| S2 取消入口统一 | PASS（源码级） | `[T]` `:90,98` | breaking：旧客户端 `400 CANCEL_TARGET_REQUIRED`；`STALE_TURN` 不取消错任务 | `[T]` `conversation-service.mjs` HEAD 有改动；测试在树 | `IMPLEMENTED-UNVERIFIED` | HEAD 重跑 + 旧客户端行为说明 | code |
| S3 凭据并发与原子性 | PASS（源码级，未降级）；唯一 `DEFERRED`：Desktop 写路径不保留注释/排版 | `[T]` `:91,99` | 同锁+原子写；负向对照 32/80 → 0 | `credentials-guard.mjs`/`secret-store.ts` 相对 `40be8ef8` **未变**（`[G]` diff 为空）；HEAD 未重跑 | `IMPLEMENTED-UNVERIFIED`；注释保留 `DEFERRED` | HEAD 重跑 s3 并发套件；注释保留另立需求 | code |
| F1 正式状态与桌面投影 | PASS（协议/投影级；unknown 已闭环） | `[T]` `:92,100,179` | 四句验收成立；`interactions.unknown` 已加；剩余主窗口不显示 unknown、精灵 idle、非永久角标 | `[T]` `nisse/.../conversation-service.mjs`、`snapshot.mjs`、`round2-unknown-ux.*` 在树；HEAD 未跑 | `IMPLEMENTED-UNVERIFIED` | HEAD 重跑 F1 + unknown UX | code |

### 1.5 E / U / R 层

| ID | 历史状态 | Source | 实际含义 | HEAD 本树证据 | 重分类 | 关闭条件 | Owner |
|---|---|---|---|---|---|---|---|
| E 工程完成 | PASS（同候选源码+安装包+15 阶段+9 原生+3 轮+18/18） | `[T]` `CURRENT-STATUS.md:64`；`[P]` `closure-40be8ef8/` | 绑定 `40be8ef8`/`10db0f13`，HEAD 无产物；E 之后又有 8 个源码修复 | 无 | `DOC-DEVIATION`（对 HEAD 不成立） | HEAD 重建 + 全部门禁重跑 | code |
| U 内测可用 | 未 PASS：`BLOCKED-EXTERNAL` + `DEFERRED` + `NOT-STARTED` | `[T]` `:65` | 真实 Provider/真人语音/TCC/试用未做 | 无 | `BLOCKED-EXTERNAL`（主）+ `DEFERRED` + `NOT-STARTED` | G2–G5/G9/G12 全闭 | user + external |
| R 公开发行 | **NOT-STARTED** | `[T]` `:66` | 仅 ad-hoc；无 Developer ID/公证/更新 feed；bundle id `ai.nisse.app` 未定 | 无 | `NOT-STARTED` | Apple 账号/证书/公证/feed 决策 | user + external |

### 1.6 已知文档门禁偏差（KNOWN-DEVIATION）

| ID | 历史状态 | Source | 实际含义 | HEAD 本树证据 | 重分类 | 关闭条件 | Owner |
|---|---|---|---|---|---|---|---|
| verify-translation-pairing | KNOWN-DEVIATION；exit 1，9 处英文对缺失 | `[T]` `CURRENT-STATUS.md:112,263` | 9 个产品新增 zh-only 文档缺英文对/`.i18n.yaml` | 偏差描述在树；未重跑（`[U]`） | `DOC-DEVIATION` | 补齐 9 对双语或登记例外 | code + user 批准 |
| verify-repository-references | KNOWN-DEVIATION；exit 1，222 处（180 既有 + 42 本索引） | `[T]` `:112,262,275` | 维护规则禁止 commit 号，状态索引要求 commit 身份；A/B/C 提案未实施 | 仅文字记录；HEAD 树已移除 57 个 evidence 文件，计数可能变化 `[U]` | `DOC-DEVIATION` | 用户批准规则适配或改身份存放形式 | user（需批准 scripts/**） |
| verify-md-wrap | KNOWN-DEVIATION；exit 1，`README.md:126`/`README.zh.md:126` | `[T]` `:112,264` | 两个既有 HTML 锚点行 | 两行仍在树 | `DOC-DEVIATION` | 改写锚点或登记例外 | code |

### 1.7 其它历史记录（review/、CHIEF、acceptance、baseline、.agent、回滚）

| ID | 历史状态 | Source | 实际含义 | HEAD 本树证据 | 重分类 | 关闭条件 | Owner |
|---|---|---|---|---|---|---|---|
| CHIEF-07 正常双击打不开 | BLOCKED-ENVIRONMENT | `[T]` `docs/roadmap/CHIEF-0.0.1.md:35` | 需正常 LaunchServices 启动 | `[T]` `review/0.0.1-mac-voice-approval-2026-10-29/RESULTS.json:10,17`（`first-launchservices`/`restart-launchservices` PASS） | `PASS`（历史候选已闭；HEAD 待新 DMG） | HEAD 重跑 15/15 | code（macOS） |
| CHIEF-09 LaunchServices 漏测 | BLOCKED-ENVIRONMENT | `[T]` `CHIEF-0.0.1.md:37` | 首次与重启均要求 `open` 启动 | 同上（`restart-launchservices`） | `PASS`（历史；HEAD 待重验） | 同上 | code（macOS） |
| CHIEF-15 临时目录运行/安装 | BLOCKED-ENVIRONMENT | `[T]` `CHIEF-0.0.1.md:43` | 缺稳定安装与旧 App 备份；实际安装待 Mac | `[T]` `product/tools/install-macos.sh` 在树；证据全用隔离 user-data，未装 `/Applications` | `BLOCKED-ENVIRONMENT` | 用户机器 `install-macos.sh` 安装一次并记录 | user |
| U-01 新包逐屏复验 | PASS；"新包逐屏复验待执行" | `[T]` `0.0.1.zh.md:62`；`[T]` `review/archive/0.0.1-interaction-closure/STATUS.zh.md:43` | 气泡 Markdown/长文本/布局 10-29 已 PASS | review 记录在 `review/archive/`；HEAD 未跑 | `IMPLEMENTED-UNVERIFIED` | HEAD UI smoke | code |
| U-02 气泡避让 | IMPLEMENTED；原生 `BLOCKED-ENVIRONMENT` | `[T]` `0.0.1.zh.md:63` | 几何测试 PASS；多屏/全屏原生未验 | `[T]` `product/tools/verify-bubble-placement.mjs` 在树 | `BLOCKED-ENVIRONMENT` | 多屏/全屏人工 | user + environment |
| U-03 桌面入口 | IMPLEMENTED；原生 `BLOCKED-ENVIRONMENT` | `[T]` `0.0.1.zh.md:64` | Dock/菜单栏逻辑在；原生观感未验 | 代码在树 | `BLOCKED-ENVIRONMENT` | 用户实机 | user |
| U-04 非语音提醒 | IMPLEMENTED；原生送达待授权 | `[T]` `0.0.1.zh.md:65` | 通知去重逻辑 PASS；系统通知授权未验 | 代码在树 | `BLOCKED-ENVIRONMENT` | 授权并核对通知 | user |
| U-05 播报层次 | PASS（夹具）；语义摘要/按章节续播 `DEFERRED` | `[T]` `0.0.1.zh.md:66`；`[T]` `acceptance-0.0.1.json:138-141` | 只有显式长度预算 | 代码在树 | `DEFERRED` | 语义摘要/续播单独立项 | code |
| UI-OPEN-1 气泡不渲染 Markdown | OPEN（未修复） | `[T]` `review/0.0.1-local-acceptance/STATUS.md:48` | 用户 2026-10-28 反馈 | `[T]` `review/archive/0.0.1-interaction-closure/STATUS.zh.md:43` 记 Markdown PASS | `PASS`（后续候选已修） | HEAD 复验气泡 Markdown | code |
| UI-OPEN-2 回复过于冗长 | OPEN（未修复） | `[T]` `STATUS.md:49` | 长汇报仍偏长 | 未找到独立关闭记录 | `DEFERRED` | 定长度上限并验收 | code |
| UI-OPEN-3 问答布局/按键反馈 | OPEN（未修复） | `[T]` `STATUS.md:50` | 选项拥挤、缺按下/选中态 | `[T]` `review/archive/0.0.1-interaction-closure/STATUS.zh.md:17` 记问答布局 PASS | `PASS`（后续候选已修） | HEAD 复验 | code |
| R002 同 UID 隔离 | `DEFERRED`（0.0.4） | `[T]` `baseline.json:133` | 同 UID 读 token 不隔离，仅登记为个人内部限制 | 代码在树；无变更 | `DEFERRED` | 原生 peer 身份/凭据方案 | external（0.0.4） |
| R003 明文凭据 | `DEFERRED`（0.0.4） | `[T]` `baseline.json:140` | 0600 明文，无 Keychain；不声称加密 | 代码在树 | `DEFERRED` | Keychain 兼容/迁移方案 | external（0.0.4） |
| R004 历史 Profile 残留 | **NOT-STARTED** | `[T]` `baseline.json:149`；`[T]` `CURRENT-STATUS.md:203` | baseline 说未开始；CURRENT-STATUS 说已在用户授权下修复（417 MiB 备份+迁移） | 两说并存；证据在 `[S]` `.agent/evidence/closure-2026-10-31/round2/real-data-migration/NOTES.md`（本机存在，未逐条核对） | `DOC-DEVIATION`（两文档冲突） | 定稿：以私密记录为准并回写 R004 | user + code |
| R005 签名/公证 | `DEFERRED`（0.1.0） | `[T]` `baseline.json:157` | 0.0.1 允许 ad-hoc，须验证首开流程 | 无 | `DEFERRED` | Apple Developer + 公证 | external |
| R006 性能 | **NOT-STARTED** | `[T]` `baseline.json:164` | 同机三冷三热、先定容差 | 只有 `f3b593b2` 候选对照 | `NOT-STARTED`（HEAD） | 新 DMG 三次启动测量 | code（macOS） |
| LEGACY-ARTIFACTS 旧 tag/Release/App 清单 | **NOT-STARTED** | `[T]` `baseline.json:171-182` | 需盘点 tag/Release/App/DMG 并保留身份 | `[G]` 远端 tag 已被重写（见 C12）；本机清单部分执行 | `IMPLEMENTED-UNVERIFIED` | 以新身份清单定稿并冻结 | user |
| ACTIONS-SETTINGS-READ | BLOCKED-EXTERNAL | `[T]` `acceptance-0.0.1.json:88` | 连接器读不到 Actions 权限端点 | 无 | `BLOCKED-EXTERNAL` | GitHub 管理员/API 复核 | external |
| V0.1 S1–S11 黄金路径 | BLOCKED | `[T]` `.agent/docs/MVP-ACCEPTANCE-0.1.md:44-54` | 需用户 Key 的 onboarding/对话/记忆/任务/审批 | 部分被 0.0.1 E 证据覆盖；真实 Key 仍无 | `BLOCKED-EXTERNAL` | 真实 Key 全链路 | user |
| V0.1 MAIN-DSH-POLLUTION | P0 未清理 | `[T]` `.agent/docs/MVP-ACCEPTANCE-0.1.md:69`；`[T]` `CURRENT-STATUS.md:203` | 历史主 DSH Profile 被写入；后续称已备份并修复 | 冲突，见 R004 | `IMPLEMENTED-UNVERIFIED` | 以私密 incident 记录收口 | user + code |
| V0.1 P-M1 记忆 | MVP PASS WITH CONDITION | `[T]` `.agent/PRODUCT-MVP-GATES.md:29` | 打包运行就绪；跨会话质量/删除/导出待 Key | 0.0.1 M2 证据在私密区 `[S]` `round2/memory/` | `BLOCKED-ENVIRONMENT` | 真实库验收 | user |
| V0.1 P-M2…P-M7 | IN PROGRESS / PARTIAL | `[T]` `MVP-ACCEPTANCE-0.1.md:32-37` | 人格/审批/电脑任务/会话/体验/交付 | 0.0.1 的 G5/G6/F1 覆盖部分；真实 Provider/交付未闭 | `IMPLEMENTED-UNVERIFIED` | 真实 Key + R 层 | user + external |
| ROLLBACK-FORMAL 正式回滚基线 | 不可用（§8.1） | `[T]` `CURRENT-STATUS.md:186-194` | 无产物同时满足全部条件 | `[P]` `0.0.1-beta-f801a59b/` DMG 存在（`7acadd6b…`） | `DEFERRED` | 用户拍板 f801a59b + 真实库迁移 | user |
| ROLLBACK-UNPROVEN 未证明项 | 未证明 | `[T]` `:202` | 真实凭据往返、更老版本、真实库降级方向 | 私密演练记录 `[P]`/`[S]` | `BLOCKED-ENVIRONMENT` | 真实库/旧包演练 | user + environment |
| ROLLBACK-RECORD-DRIFT `76d13562…` | ROLLBACK-RECORD-DRIFT + VERIFIED-AT-ALTERNATE-PATH | `[T]` `:166` | 记录路径失效但替代路径可验证 | `[U]` 本机未复核替代路径 | `DOC-DEVIATION`（已登记为可验证） | 更新记录路径 | code |
| RC3-CLOSURE 同名 DMG | 未验收，不作回滚包 | `[T]` `:167` | SHA 不同、来源 `mvp/rc3-closure`、旧报告不建议接受 | 不在树 | `DEFERRED` | 明确处置（保留/删除） | user |
| ATTEMPT1-LAUNCHSERVICES | **FAIL**（首次验收） | `[T]` `CURRENT-STATUS.md:50` | 首次 `first-launchservices` FAIL，重跑 15/15；归因环境时序 | 日志路径 `.agent/evidence/closure-2026-10-31/attempt1-launchservices-fail/` **在 HEAD 树不存在**（`[S]` 存在） | `DOC-DEVIATION`（与任务书 Phase 6"首次失败不得覆盖"冲突） | 保留失败记录并在新候选说明 | code |
| CAND3-G18-1OF3 | **FAIL**（首轮 1/3） | `[T]` `:158` | 候选 3 G18 首轮只有 1/3，修夹具激活时序后 3/3 | 同上，历史记录保留 | `DOC-DEVIATION`（夹具改动后 PASS，需说明） | 新候选不复用旧结论 | code |
| DOCSYNC-FULL-CORPUS | **FAIL**（doc-sync/packaging 测试） | `[T]` `review/archive/0.0.1-candidate-2026-10-29/RESULTS.json:38`；`[T]` `review/archive/0.0.1-rebuild-2026-10-29/RESULTS.json:74,82` | 全仓 doc-sync 与旧打包用例失败，保留原样 | 记录在 `review/archive/` | `DOC-DEVIATION` | 同 1.6 文档门禁处置 | code |
| PYTHON-VOICE-TESTS | BLOCKED-ENVIRONMENT（无 voice venv） | `[T]` `CURRENT-STATUS.md:109` | 语音 Python 单测未被 E 证据覆盖 | 本机 `.mvv-build/voice-venv` 存在（`[G]`，untracked）；HEAD 未跑 | `IMPLEMENTED-UNVERIFIED` | HEAD 跑 `unittest discover` + smoke-voice | code（macOS） |
| V001-11-RESIDUAL | IN-PROGRESS；13 个失败未入入口 | `[T]` `review/0.0.1-local-acceptance/STATUS.md:67` | 上游预期与产品行为不一致；后由后续提交修复并纳入入口 | `[T]` `verify-local.sh:30` 已含；`[S]` 544 passed | `IMPLEMENTED-UNVERIFIED` | HEAD 全绿 | code |
| 0.0.1 STABLE 本身 | （目标） | `[T]` `0.0.1.zh.md:3`；`[T]` `CURRENT-STATUS.md:32` | 仍是 `0.0.1-beta2`，未去 beta、未 tag/Release | HEAD 无产物、无 tag | `NOT-STARTED` | 本文全部 PASS 后再冻结 | user + code |

## 2. 证据有效性审计（CURRENT-STATUS 每条 PASS 声明的绑定与可复用性）

| 声明 | 文档行 | 绑定 commit / 产物 | HEAD 树木内证据 | 可用于 HEAD？ | 结论 |
|---|---|---|---|---|---|
| §2 最近原生验收 base 15/15 | `[T]` `CURRENT-STATUS.md:44` | `40be8ef8` / `10db0f13` | 无；`[P]` `closure-40be8ef8/evidence/base-RESULTS.json` 15/15 且 SHA 与文档一致 | 否 | STALE（源码之后又变 8 提交） |
| §2 native 9/9 | `[T]` `:44` | 同上 | 无；`[P]` `native/B2-NATIVE-RESULTS.json` 9 项存在 | 否 | STALE |
| §2 三轮回放 3/3 | `[T]` `:49` | 同上 | 无；`[P]` `native/summary.json` `rounds:3, firstAttemptSuccesses:3, sameShaEveryRound:true` | 否 | STALE |
| §2 B2 18/18 + 边界 16/8/1 | `[T]` `:48` | 同上 | 无；`[P]` `native/gate-map.json` summary 一致 | 否 | STALE |
| §2 attempt1 失败重跑 | `[T]` `:50` | 同上 | 无；日志只在 `[S]` | 否 | 记录真实但路径失效 |
| §4.2 Node 378/378、host-integration 233/233 | `[T]` `:104` | `40be8ef8` 干净树（构建前） | 无；`[S]` `lead-gates/01-node-test.log:370-372` 为 **tests 369 / pass 369**，未找到 378 的日志 | 否 | UNVERIFIED（疑为 +9 个 `round2-unknown-ux` 用例后未落日志） |
| §4.2 build 9/9、typecheck 5/5 | `[T]` `:105` | 同上 | 无；`[S]` `lead-gates/02-build.log` `9 passed` | 否 | STALE |
| §4.2 vitest 33 files + 544 tests | `[T]` `:106` | 同上 | 无；`[S]` `lead-gates-r2/02-vitest.log` `33 passed / 544 passed / 2 skipped` | 否 | STALE（数字可复核） |
| §4.2 dev-doctor 8P/2W/9U；smoke 全 exit 0 | `[T]` `:107-108` | 同上 | 无；`[S]` `lead-gates/04-dev-doctor.json` 存在 | 否 | STALE |
| §4.2 Python 语音单测未覆盖 | `[T]` `:109` | — | 无 | — | 真实边界，保留 |
| §7 unknown UX PASS | `[T]` `:179` | `40be8ef8` | `[T]` `round2-unknown-ux.test.mjs`、`round2-unknown-ux.spec.ts` 在树；HEAD 未跑 | 否 | STALE（conversation-service 已改） |
| §3 E PASS | `[T]` `:64` | `40be8ef8`/`10db0f13` | 无 | 否 | STALE + DOC-DEVIATION |
| §4 G0/G1/G10/G11 | `[T]` `:76,77,86,87` | 同上 | 无 | 否 | STALE |
| §4 G3/G5/G6/G8 PASS 片段 | `[T]` `:79,81,82,84` | 同上 | 仅测试源码在树 | 否 | STALE |
| §4 S1/S2/S3/F1 | `[T]` `:89-92` | `40be8ef8`（S3 源码未变） | 测试在树；S3 相关源码 diff 为空 | S3 源码级可草案复用，但仍需重跑 | STALE（其余） |
| §4 B2 18/18 | `[T]` `:93` | `40be8ef8` | 无 | 否 | STALE |
| §6.2 v0.1 INTERNAL MVP—CONDITIONAL | `[T]` `:148` | v0.1 `a5dd919a`/`2ee96bb2…` | 无（`.agent/docs` 有报告） | 否 | 历史，保留 |
| §6.3 回滚候选 f801a59b | `[T]` `:164,200` | `f801a59b`/`7acadd6b…` | `[P]` `0.0.1-beta-f801a59b/` DMG 存在（`[G]` 未复核 SHA） | 该候选独立于 HEAD，可作回滚证据 | 可复用（回滚用途，非 HEAD PASS） |
| §0 公开发布事实 | `[T]` `:11-17` | 远端 refs | `[G]` `origin/main`=HEAD、4 heads、tag 已重写 | 部分可复核 | 见 §4 矛盾表 |

历史误记/不可复核清单（按"CURRENT-STATUS 承认 Actions 573→573 被撤回"这一模式追查）：

1. **Node 测试数 378 与 369**：CURRENT-STATUS §4.2 写 378/378，现存 `[S]` `lead-gates` 日志是 369/369（`01-node-test.log:370-372`、`05-postcommit-node-test.log:370-372`）；未找到 378 的运行日志。UNVERIFIED。
2. **host-integration 233/233**：§4.2/§7 写 233；`[S]` 无单包汇总日志，只有全量 369；无法复核 233 的分母。
3. **Python 82 / 78 / 48 / 32 / 15**：`[T]` `review/0.0.1-mac-voice-approval-2026-10-29/STATUS.zh.md:27`（82）、`docs/roadmap/0.0.1.zh.md:53`（78）、`review/0.0.1-local-acceptance/STATUS.md:13`（32）、`voice-task-lifecycle/README.zh.md:29`（15）分属不同候选但行文未标身份。
4. **f801a59b DMG 大小 702,229,423 B vs 702,230,791 B**：已由 `CURRENT-STATUS.md:164` 自认"以实测为准"，属已登记偏差。
5. **v0.1 DMG SHA `120e7b83…`（文档）vs `2ee96bb2…`（实测）**：`CURRENT-STATUS.md:148` 自认"重建后未回写，差异如实保留"。
6. **74 tests vs 144 tests**：`baseline.json:23` 自认历史 12 文件选择未记录、复审者重放得到 144，74 计数未被独立复现。
7. **12/12 vs 15/15 验收阶段**：`review/0.0.1-local-acceptance/RESULTS.json:8-20`（accept-macos.sh 12 阶段）与 `CURRENT-STATUS.md:44`（accept-beta2-macos.sh 15 阶段）并存，文档未逐处标明脚本差异。
8. **证据路径失效**：`CURRENT-STATUS.md:50` 指向 `.agent/evidence/closure-2026-10-31/attempt1-launchservices-fail/`，HEAD 树无此目录（只在 `[S]`）；§4.2/§7 的日志同样不在树。
9. **"E 层 PASS 但源码已变"**：这是最严重的 stale pattern——`40be8ef8` 之后 8 个提交改了 30 个源码/测试文件（`[G]`），其中 `product/pet/src/*`、`nisse/.../conversation-service.mjs`、`sandbox-guard.mjs`、`voice-worker-src/*` 都在 E/U 门禁覆盖面上，E PASS 不可外推。
10. **公开清理改变字节**：`5d8acc678e..HEAD` 有 20 个文件被占位符改写（2 个 shipped src），因此即使按 `5d8acc678e` 重建也不会得到 `10db0f13`；任何新 DMG 都是新身份（CURRENT-STATUS §10 规则本身承认这点）。

## 3. 0.0.1 稳定版 gap 清单

### (a) 本机可做的代码/测试/文档工作

1. 统一入口重跑：`bash product/tools/verify-local.sh`（需 `.mvv-build/voice-venv`；本机已存在，untracked）。它覆盖 Node、typecheck、build、35 个 Vitest 文件、smoke、Python unittest。
2. 单独复核 §4.2 数字：`node --test product/pet/tests/*.test.mjs nisse/packages/host-integration/tests/*.test.mjs product/tools/tests/*.test.mjs`，确认是 369 还是 378，并写新记录。
3. 单独复核 vitest 列表：`NODE_USE_ENV_PROXY=0 pnpm exec vitest run --maxWorkers=1 $(sed -n 's/.*vitest run --maxWorkers=1 //p' product/tools/verify-local.sh)`（或直接读脚本第 30 行列表）。
4. 文档门禁实测并落账：`node product/tools/verify-product-docs.mjs`、`node product/tools/verify-upstream.mjs`、`pnpm exec tsx scripts/verify-translation-pairing.ts`、`scripts/verify-repository-references.ts`、`scripts/verify-md-wrap.ts`；在 HEAD 上重新计数（旧 9/222/2 未复核）。
5. 修正 CURRENT-STATUS 身份章节：§1/§2/§6.2 绑定 `40be8ef8`，与 HEAD `7bb579554f` 冲突；按 §10 维护规则要么把 §1–§9 明标为历史快照并新增 HEAD 段，要么重写（`[T]` `product/CURRENT-STATUS.md:16,30,270-276`）。
6. 修正跨文档状态：`docs/roadmap/0.0.1.zh.md:21-24`（V001-09/10/11/12）、`CHIEF-0.0.1.md:35,37`（07/09 已闭）、`UPSTREAM.txt:5`（`0.0.1-beta` → beta2）、`acceptance-0.0.1.json` 整体标注为历史检查点。
7. 消解 R004/MAIN-DSH-POLLUTION 两说：把私密 `round2/real-data-migration/NOTES.md` 结论回写 maintenance 文档，并更新 `baseline.json:149`。
8. 处置 UI/UX 遗留：气泡不渲染 Markdown 与问答布局已由 10-29 记录关闭，需在 HEAD 复验；"回复冗长"仍为 `DEFERRED`（`review/0.0.1-local-acceptance/STATUS.md:49`）。
9. 决定 S3 注释/排版 `DEFERRED` 的归属（实现保留注释的写入器，或写成文档化限制），并补 `withFileLock` 的并发回归到默认入口。
10. 新证据落盘：按 LOCAL 计划 §8 建 `review/<date>-<candidate>/`，绑定源码 SHA/tree、DMG SHA-256、命令 exit code；不得复用 `review/` 内旧结论。

### (b) 只需本机 macOS 动作（构建/安装/启动）

1. 冻结后构建：`bash product/tools/build-macos.sh`（需干净已提交工作区；约 5.8 GiB 增量、守卫阈值 8 GiB）。
2. 本机完整入口：`bash product/tools/verify-local.sh`（macOS 上可用真实 Chromium/媒体链路）。
3. 打包验收：`bash product/tools/accept-beta2-macos.sh <new.dmg> [manifest] [outDir]`（期望 base 15/15）。
4. 原生检查：`node product/tools/accept-native-beta2.mjs --app <dsh-bot.app> --run <run-dir> --manifest <macos-build.json>`（期望 9/9，含 C0–C7）。
5. 门禁映射：`node product/tools/gate-map.mjs --evidence <run-dir> --verify-log <log> --verify-exit-code 0 --native <B2-NATIVE-RESULTS.json> --accept <RESULTS.json> --stability <summary.json> --dev-doctor <report.json> --manifest <macos-build.json> --source-commit 7bb579554f --exit-code`（期望 18/18 + 边界 16/8/1）。
6. 三轮回放：`node product/tools/stability-beta2.mjs --dmg <new.dmg> --manifest <macos-build.json> --run <run-dir> --rounds 3`。
7. 安装/替换演练：`bash product/tools/install-macos.sh <dsh-bot.app>`（默认保留旧 App；`--replace` 才备份替换）。
8. 气泡几何：`node product/tools/verify-bubble-placement.mjs <user-data-with-debug-port>`（该脚本在 HEAD `product/tools/` 中存在；审计期间其它参与者已在脏工作树删除它，执行时须以提交点/HEAD 为准）。
9. 全屏可见性人工确认：在真实 App 打开全屏 DSH 主窗口，确认气泡 `setAlwaysOnTop('screen-saver')` + `visibleOnFullScreen` 生效（`review/0.0.1-mac-bubble-level-2026-10-29/STATUS.zh.md:21-23` 尚未验证）。

### (c) 需要人类用户（真实 Key/麦克风/TCC/个人数据/授权）

1. 在 DSH 设置 → Bot 填入 LLM 与 DashScope Key（解锁 G2/G3/G4/G6）。
2. 授予麦克风 TCC，完成外放回声、耳机、连续十轮、抢话、停止播报、录音取消验收（G4/G5）。
3. 物理点击穿透、Spaces、多屏缩放、物理拖动（G9；多屏需硬件）。
4. 真实个人 Hindsight 库（≈470 MiB）的升级与降级方向迁移、真实凭据往返（回滚 §8.2 未证明项）。
5. 拍板 `f801a59b` 是否为正式回滚基线（`CURRENT-STATUS.md:120`）。
6. 发布授权：Apple Developer 账号/证书、公证流程、更新 feed 决策（R 层）。
7. G12 试用：作者连续使用 + 3–5 名技术友好用户一周，并同意数据范围。
8. 决定 bundle id（`ai.nisse.app` 仍为内部暂定）。
9. 批准修改上游 `scripts/**` 以处置 `verify-repository-references` 偏差（`CURRENT-STATUS.md:275` 明确需用户批准）。

### (d) 需要外部服务/环境

1. Developer ID 签名、公证与更新源（Apple 服务，0.1.0 目标）。
2. 真实 LLM/ASR/TTS Provider 的可用性、额度与费用。
3. GitHub Actions/Dependabot 管理员级冻结状态与 PR/运行清单（API 不可读，`acceptance-0.0.1.json:88`）。
4. 真实网络故障/代理矩阵（系统 SOCKS、不可达代理、断网恢复）。
5. 多显示器/其它 App 全屏等环境条件（单显示器无法自动构造，gate-map 已记为 ENV 边界）。

## 4. 矛盾登记表（两份维护文档对同一事实的不同断言）

| ID | 事实 | 文档 A | 文档 B / 实际 | 影响 |
|---|---|---|---|---|
| C01 | `main` 当前 SHA | `[T]` `CURRENT-STATUS.md:12`：`f873a44a…` | `[G]` 实际 `origin/main`=`7bb579554f`（其后另有 3 个提交） | §0 的"当前"锚点过期 |
| C02 | 唯一代码工作树/分支 | `[T]` `CURRENT-STATUS.md:27`：`dsh-bot-closure` + `work/0.0.1-closure-final` | `[G]` 本会话树 `dsh-bot-final`、分支 `work/0.0.1-release`；`[G]` 共 5 个 worktree | 指示读者去错目录 |
| C03 | 是否已推送 | `[T]` `CURRENT-STATUS.md:30`：分支仅本地、未推送 | `[T]` `:13` 说与 `main` 同提交；`[G]` `origin/main`=HEAD | 同一文件内自相矛盾（§0 覆盖 §1，但 §1 未标注历史） |
| C04 | 仓库可见性 | `[T]` `CURRENT-STATUS.md:91`（S3）：仍在私有仓库 | `[T]` `:11`：2026-11-02 起 PUBLIC | 安全描述与发布状态冲突 |
| C05 | E 层是否当前 PASS | `[T]` `CURRENT-STATUS.md:64`：E PASS | `[G]` `40be8ef8` 不是 HEAD 祖先，HEAD 源码多 8 个修复提交、无产物 | 最严重的 stale PASS |
| C06 | V001-11 状态 | `[T]` `0.0.1.zh.md:23`：VERIFIED | `[T]` `review/0.0.1-local-acceptance/STATUS.md:67`：IN-PROGRESS、13 个失败未入默认入口 | 同一工作项两种结论 |
| C07 | V001-12 Actions 计数 | `[T]` `0.0.1.zh.md:24`：新增 0 | `[T]` `baseline.json:61-84`：结论撤回、新增 68 | roadmap 未回写撤回结论 |
| C08 | V001-09 状态 | `[T]` `0.0.1.zh.md:21`：DEFERRED | `[T]` `review/0.0.1-local-acceptance/STATUS.md:65`：IMPLEMENTED（记录）；`[T]` `CURRENT-STATUS.md:126`：清理已执行 | DEFERRED 已名不副实 |
| C09 | 正常双击/LaunchServices | `[T]` `CHIEF-0.0.1.md:35,37`：BLOCKED-ENVIRONMENT | `[T]` `review/0.0.1-mac-voice-approval-2026-10-29/RESULTS.json:10,17`：first/restart-launchservices PASS；`CURRENT-STATUS.md:44` 15/15 | CHIEF 未更新，稳定版判定依据不清 |
| C10 | "当前检查点"指向 | `[T]` `docs/roadmap/0.0.1.zh.md:3`、`CHIEF-0.0.1.md:5` 均链接 `acceptance-0.0.1.json` | 该 JSON 是 `f9d65fdd`/`0.0.1-beta`/Linux（`acceptance-0.0.1.json:2,20,23`），早于 beta2/`40be8ef8` | 维护文档把 beta1 检查点当"当前" |
| C11 | "基线"指向 | `[T]` `docs/roadmap/README.zh.md:11` 把 `baseline.json` 作为 beta2 当前线基线 | `[T]` `baseline.json:6-8`：分支 `fix/voice-task-lifecycle-20261027`、提交 `fde627fb…`（`[G]` 不在 HEAD 祖先链） | 基线文档与当前线脱节 |
| C12 | beta tag 身份 | `[T]` `CURRENT-STATUS.md:149`：`0.0.1-beta1=de5f10dc…`；`baseline.json:174-175`：`v0.0.1-beta=5418caec…` | `[G]` 远端 `0.0.1-beta1` 为 annotated tag `1b6f71de` → commit `b739c25c`；`v0.0.1-beta` 为 lightweight → `06bd4c27` | 公开清理重写了 tag；两文档的"真实身份"已不等于发布 tag |
| C13 | f801a59b DMG 字节数 | `[T]` `review/0.0.1-mac-bubble-level-2026-10-29/STATUS.zh.md:4`：702,229,423 B | `[T]` `CURRENT-STATUS.md:164`：实测 702,230,791 B（已登记"以实测为准"） | 已知偏差，保留 |
| C14 | v0.1 DMG SHA | `[T]` `.agent/docs/MVP-ACCEPTANCE-0.1.md:5`：`120e7b83…` | `[T]` `CURRENT-STATUS.md:148`：实测 `2ee96bb2…`（已登记差异） | 历史身份漂移 |
| C15 | 验收阶段数 | `[T]` `review/0.0.1-local-acceptance/RESULTS.json:8-20`：12 阶段 | `[T]` `CURRENT-STATUS.md:44`：15 阶段 | 两个脚本未标名，易被读成同一结论 |
| C16 | 测试计数 | 见 §2 历史误记清单第 1–3、7 条 | 同左 | 数字与候选身份脱钩 |
| C17 | 远端分支 | `[T]` `review/0.0.1-local-acceptance/STATUS.md:39`："远端仅剩 main" | `[G]` 远端 4 个 head（main、work/0.0.1-beta2、work/0.0.1-closure、work/0.0.1-closure-final）+ 27 个 pull ref | 冻结期结论过期 |
| C18 | 当前开发分支 | `[T]` `README.md:15`：`work/0.0.1-closure-final` | `[G]` 本地 `work/0.0.1-closure-final`=`5d8acc678e`（未推送历史线）、当前树在 `work/0.0.1-release` | 本地读者会切到旧线 |
| C19 | product/evidence 是否存在 | `[T]` `CURRENT-STATUS.md:15`：已归档出库 | `[T]` `README-MVP.zh.md:51`、`LOCAL-0.0.1.zh.md:130` 仍按"入库证据"措辞；`[G]` HEAD 删除 57 个文件 | 归档动作与文档引用不同步 |
| C20 | 产品版本 | `[T]` `UPSTREAM.txt:5`：`0.0.1-beta`；`0.0.1.zh.md:3`：`0.0.1-beta` | `[T]` `product/versions.json:4`、`apps/desktop/package.json`、`README.md:15`：`0.0.1-beta2` | 维护文件版本号不一致 |
| C21 | 路线图是否"当前" | `[T]` `docs/roadmap/README.zh.md:11,26`：beta2 当前开发线 | `[T]` `0.0.1.zh.md:3`：产品仍为 beta 且"等待新候选" | 同一目录两种版本状态 |
| C22 | 首次失败能否覆盖 | 任务书 §6 Phase 6：首次启动失败不能通过第二次成功覆盖 | `[T]` `CURRENT-STATUS.md:50`：attempt1 FAIL → 重跑 PASS 并归因环境 | 验收规则被解释性绕过，需明示处置 |
| C23 | R004 历史污染 | `[T]` `baseline.json:149`：NOT-STARTED | `[T]` `CURRENT-STATUS.md:203`：已在用户授权下修复 | 同一事实两个状态 |
| C24 | "唯一当前事实入口" | `[T]` `CURRENT-STATUS.md:3` | `[T]` `0.0.1.zh.md:3`、`README.zh.md`、`acceptance-0.0.1.json`、`CHIEF` 各自断言状态 | 入口唯一性与现实不符 |
| C25 | 文档门禁 222 处 | `[T]` `CURRENT-STATUS.md:112`：180+42=222 | HEAD 已删 57 个 evidence、移 105 个 review 文件；未重跑 `[U]` | 计数可能过期 |
| C26 | 远端是否无 PR/tag/Release | `[T]` `CURRENT-STATUS.md:36`（历史"未打 tag"）、`:13`（合并） | `[G]` 远端存在 2 个 tag、4 个 head、27 个 pull ref；Release/可见性 `[U]` | "未推送/未发布"的旧描述与公开态混用 |

## 5. 汇总

**历史阻断项（FAIL / BLOCKED-* / DEFERRED / NOT-STARTED / KNOWN-DEVIATION）的重分类计数**（按 §1 表中历史状态单元格含上述词的行统计，共 54 行：V001 4 + G 9 + B2 16 + S3 1 + U/R 2 + 文档门禁 3 + 其它 19）：

| 新状态 | 数量 | 具体项 |
|---|---|---|
| `PASS` | 4 | V001-06、V001-09、CHIEF-07、CHIEF-09（均为历史候选已闭环；HEAD 仍需新 DMG 复核） |
| `IMPLEMENTED-UNVERIFIED` | 2 | LEGACY-ARTIFACTS、PYTHON-VOICE-TESTS |
| `NOT-STARTED` | 1 | V001-10 |
| `DOC-DEVIATION` | 4 | R004（两文档冲突）、ATTEMPT1-LAUNCHSERVICES、CAND3-G18-1OF3、DOCSYNC-FULL-CORPUS |
| `BLOCKED-EXTERNAL` | 1 | V0.1 S1–S11（由泛化 BLOCKED 收敛为外部 Key 依赖） |
| 维持原阻断类别 | 39 | V001-05；G2–G9/G12；B2 边界 16 项；S3 的 `DEFERRED`；U 层；R 层；CHIEF-15；U-02/03/04/05；ACTIONS-SETTINGS-READ；R002/R003/R005；R006 |
| `KNOWN-DEVIATION → DOC-DEVIATION`（映射，非解除） | 3 | translation-pairing、repository-references、md-wrap |

**PASS 类降级审计**：§2 表列出的 CURRENT-STATUS PASS/已验证声明全部绑定 `40be8ef8`/`10db0f13`（或更早候选）：0 条可直接用于 HEAD `7bb579554f`；1 条源码未变可草案复用（S3 的 `credentials-guard.mjs`/`secret-store.ts`，仍需重跑）；1 条独立于 HEAD 可继续使用（`f801a59b` 回滚候选，`[P]` 存在）；其余全部为 STALE，需在 HEAD 重跑或重出产物。

**结论一句话**：0.0.1-beta2 的"实现"证据链基本完整，但"当前身份"已断——HEAD 没有任何绑定产物与验收记录；到稳定版还差一次 HEAD 冻结构建 + 全套 E 门禁重跑 + U/R 层人工与外部条件，而不是再补一次文字结论。
