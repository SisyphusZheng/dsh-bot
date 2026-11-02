# Phase 0 审计报告（dsh-bot 0.0.1 收尾）

审计基线：`work/0.0.1-release`，HEAD `7bb579554f0ece319d6e77e916feafa147ae06c2`（= `origin/main` = `origin/work/0.0.1-closure-final`），产品 `0.0.1-beta2` → 本轮收尾目标 `0.0.1`，Runtime 固定 `0.2.1-rc.3`。本文件是 Phase 0 的汇总结论；逐项证据在四个审计文件里，不在此重复。

## 1. 交付物

| 文件 | 内容 |
|---|---|
| [baseline.json](baseline.json) | 机器可核验基线：git 身份、远端 ref、工具链、磁盘、既有产物清单、已知偏差、环境能力边界 |
| [architecture-map.md](architecture-map.md) | 进程拓扑、模块职责/依赖/生命周期/测试、三条关键调用链、依赖方向违规 |
| [ownership-matrix.md](ownership-matrix.md) | 17 项权威状态表、P0–P3 重复所有者、任务书 §2.3 九点逐条结论、生命周期对称性 |
| [slop-inventory.md](slop-inventory.md) | S1–S6 共 66 项，含分类、证据、风险、删除前验证 |
| [issue-matrix.md](issue-matrix.md) | 54 条历史 FAIL/BLOCKED/DEFERRED 重分类、证据有效性审计、Gap 拆分、矛盾登记 |
| [checkpoint.json](checkpoint.json) | 阶段状态、决策、阻塞与下一步 |

## 2. 必须先修的结构性缺陷（本报告发现，非历史文档所述）

### 2.1 公开清理提交删掉了上游完整性清单，已破坏构建与本机验证入口

`product/upstream-integrity.json.gz` 在 `5d8acc678e` 及更早的每次候选里都被跟踪，2026-11-02 的公开清理把它当成"生成型证据"移出库。但它是 `product/tools/verify-upstream.mjs:6` 的唯一输入，而该脚本是 `product/tools/verify-local.sh:17` 和 `product/tools/build-macos.sh:39` 的早期步骤。

后果：公开 HEAD 上 `verify-local.sh` 与 macOS 生产构建都会在第一阶段以 ENOENT 失败，且库内没有生成器可以重建它。

处理：从 `5d8acc678e` 恢复（blob 与 `5d8acc678e:product/upstream-integrity.json.gz` 完全一致，`git hash-object` = `918b460aad19bf8763e3b6a2ab6321b3cfd8dd90`）。

### 2.2 同一个清理提交改了 24 个上游文件却没有登记 allowlist

清理把私有地址示例替换为 `<PRIVATE-IP>`，涉及 20 个上游源码/测试文件与 `docs/cli-help*.md`、`docs/user/guide/network-proxy*`。`product/upstream-allowlist.json` 未同步，因此即使恢复清单，`verify-upstream` 仍会对这 24 个文件报 SHA 不匹配。

处理：逐个人工复核差异（全部是示例地址替换或双语配对记录重录，行为未变），补登 26 项 allowlist 条目并写明理由；`apps/desktop/src/main.ts` 的既有条目随本轮修改刷新 SHA。结果：`PASS 16347 official files, 82 explicit product overrides`。

这是本轮最重要的发现：**0.0.1 之前的"E 层 PASS"绑定的是 `40be8ef8`，而公开 HEAD 连自己的完整性门禁都跑不起来。**

### 2.3 版本身份有三处硬编码副本

`nisse/packages/host-integration/lib/index.js:390`、同文件 `:1449`（`host.epoch` 事件）、`lib/conversation-service.mjs:1328` 各写死 `'0.0.1-beta2'`/`'0.2.1-rc.3'` 回退；全库没有 `NISSE_PRODUCT_VERSION` 的写入点，所以打包后的应用上报的就是字面量。dev-doctor 对版本漂移只报 WARN，不判 FAIL。

处理见 §3。

## 3. 本轮已实施的修复

| 项 | 原问题 | 新实现 | 验证 |
|---|---|---|---|
| 版本单一来源 | 3 处硬编码回退，无运行时权威 | 新增 `nisse/packages/host-integration/lib/identity.mjs`：产品/运行期版本只从环境读取，缺失时报 `unknown`；新增 `apps/desktop/src/product-identity.ts`，由 Desktop 在唯一 host spawn 点注入 `app.getVersion()` 与运行期 manifest 版本 | `identity.test.mjs` 3 项 + `product-identity.spec.ts` 3 项；另有一条守卫断言"Host bundle 里不得出现被声明的产品版本字面量" |
| 版本漂移门禁 | dev-doctor 只 WARN | 版本不一致改为 `FAIL` | `node product/tools/dev-doctor.mjs` identity 检查 |
| 假设置 | `app.autoStart`/`app.keepRunning` 有 UI、有持久化、无任何消费者（全库无 `setLoginItemSettings`，关窗永远只隐藏） | 新增 `apps/desktop/src/launch-settings.ts`：开机启动写入登录项（仅打包版，默认关闭、显式启用）；关闭窗口按设置决定隐藏或退出 | `launch-settings.spec.ts` 3 项 |
| 桌面存在性 | `/v2/stream`（语音 Worker 长连接）也把桌面标记为"已连接"；`hasLocalUi` 只看 legacy SSE | 从 `/v2/stream` 移除 presence 标记；`hasLocalUi` 加入 v2 桌宠 presence | host-integration 242/242 |
| 陈旧快照 | `welcome-renderer.client.spec.tsx` 8 项内联快照仍写 "DeepSeek Harness"，因该 spec 不在任何门禁内而长期未被发现 | 期望值跟随产品名 `dsh-bot`，并把该 spec 纳入 `verify-local.sh` | 30/30 pass |
| 上游测试漂移 | `tray.spec.ts` 仍断言 "DeepSeek Harness" | 期望值跟随产品名，纳入门禁 | 3/3 pass |
| 测试复制版本事实 | `development-project.spec.ts`、`smoke-pet-ui.mjs`、4 个 host-integration 测试、Python media fixture 各自写死版本 | 改为读 `product/versions.json`（Python fixture 改为合成值 `0.0.0-fixture`） | 各套件重跑通过 |
| 双语配对失同步 | 产品改过的 2 个上游 `.i18n.yaml` 记录未重录 | `verify-translation-pairing.ts --write <pair>` 重录 | 该门禁只剩 10 处历史 zh-only 文档 |
| 孤儿工具 | `product/tools/verify-bubble-placement.mjs`、`closure-f1-final-run.sh` 全仓零消费者 | 删除（历史 review 记录保留原文不动） | 全仓引用检索 |
| 死 CI | `.github/workflows/rc3-upgrade-candidate.yml` 的 push 触发器指向不存在的分支，升级早已完成 | 退役该 workflow | `git ls-files .github/workflows` |
| 版本文档重复 | README/README.zh.md/roadmap README 各自复述产品版本 | 只保留链接到 `product/CURRENT-STATUS.md` | `verify-product-docs.mjs` PASS |

## 4. 保留但需要决策的问题（未在本轮擅自处理）

1. **审批所有权 P0-1/P0-3/P0-4**（`ownership-matrix.md` §2）：气泡双写者、`/approval` 的 fallback 绕过 registry revision 校验、"始终允许"只存在于 legacy 端点。三者需要产品裁决与真实双窗口验收，风险高于本轮允许的改动面，记为 0.0.2 第一优先。
2. **TTS 播报双状态机**：Host 由文本流驱动、Worker 才代表真实音频，Worker 不上报播放结束。
3. **`nisse/packages/host-integration/lib/` 源码放在被 `.gitignore:7` 覆盖的目录**（force-add）：布局缺陷，搬迁会影响 `main`/`exports`/测试/打包，需单独一轮。
4. **10 处 zh-only 产品文档**缺英文对与 `.i18n.yaml`（`verify-translation-pairing` 唯一剩余失败面）。
5. **`verify-repository-references` 198 条**：产品状态索引要求记录提交身份，与上游"维护文件禁止引用 commit"的规则冲突，需策略裁决。

## 5. 结论

Phase 0 门禁通过：六份交付物齐全，且已发现并修复两类"公开 HEAD 无法自证"的结构性缺陷（完整性清单缺失、allowlist 未同步）。历史 PASS 一律未外推到 HEAD；本轮所有结论来自本树实际命令输出。
