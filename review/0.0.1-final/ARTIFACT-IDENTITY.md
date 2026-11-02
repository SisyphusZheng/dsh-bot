# 交付产物身份复核（0.0.1 最终候选）

复核时间：2026-11-02（本轮）。全部数值由本轮命令重新计算，不引用上一轮报告里的转述值。审计 HEAD `36199bda6e74ca78d8f5dbb1af9f0f2fe3dd0be4`。

## 1. 身份总表

| 项 | 值 | 复核方式 |
|---|---|---|
| 最终仓库 HEAD | `36199bda6e74ca78d8f5dbb1af9f0f2fe3dd0be4` | `git rev-parse HEAD` |
| 最终 tree | `c731c4685b588ed33ba3352489c1b64dcf770019` | `git rev-parse HEAD^{tree}` |
| 分支 | `work/0.0.1-release`（工作树干净，`git status --porcelain` 为空） | `git status` |
| DMG 构建源码 | `884fdb12cda0e930a2a43ca4953322710d76c6a0` | `macos-build.json.sourceCommit` + `app.asar` 内 `dshBuildCommit` |
| DMG 文件 | `dsh-bot-0.0.1-884fdb12-mac-arm64-unsigned.dmg` | 交付副本路径见 §2 |
| DMG SHA-256 | `127551d1982d70a9640cc921e559b23a873984a16376a2943a4b76c70c0fc015` | `shasum -a 256`，交付副本与构建输出两处一致 |
| DMG 大小 | `702,248,231 B` | `stat -f %z` |
| app.asar SHA-256 | `cb4a458120ea76976afc3cc009fbbe81db602c66aedd936da94887295dc28395` | **从 DMG 挂载后重算**，与构建期记录一致 |
| 产品版本 | `0.0.1` | `CFBundleShortVersionString` + asar `package.json.version` |
| Runtime 版本 | `0.2.1-rc.3` | `product/versions.json`、`apps/cli/package.json`（`dev-doctor` 校验一致） |
| Bundle 标识 | `ai.dshbot.app` | `CFBundleIdentifier` + asar `dshDesktopAppId` |
| 签名 | ad-hoc（`Signature=adhoc`，`TeamIdentifier=not set`） | `codesign -dv --verbose=2` |
| 签名完整性 | `codesign --verify --deep --strict` → PASS | 本轮对 DMG 内 App 重跑 |
| Gatekeeper | `BLOCKED-EXTERNAL`（未公证，首次打开需系统允许流程） | `native-signatures.json` |
| 打包源码是否干净 | `dshBuildDirty=false` | asar `package.json` |

## 2. 交付位置

- DMG 与证据副本：`~/Documents/projects/dsh-bot-candidates/0.0.1-final-884fdb12/`
  - `dsh-bot-0.0.1-884fdb12-mac-arm64-unsigned.dmg`、`DMG-SHA256.txt`、`macos-build.json`、`native-signatures.json`、`base-RESULTS.json`、`B2-NATIVE-RESULTS.json`、`stability-summary.json`、`gate-map.json`
- 构建输出原位：`apps/desktop/.desktop-build/targets/mac-arm64/unsigned-artifacts/dsh-bot-0.0.1-884fdb12-mac-arm64-unsigned.dmg`
- 验收证据：`.mvv-build/acceptance-0.0.1-884fdb12/`（含 `attempt1-failed/` 首次失败原始输出、`native/stability/` 三轮结果）
- Git Bundle：`~/Documents/projects/dsh-bot-backups/0.0.1-final-20261102/0.0.1-final-all-refs.bundle`，SHA-256 `6716167b84a01f28b9fe46ad5d08053a82ba18994bfcbb7756aa73a9bba60663`，`git bundle verify` → okay

## 3. 最终 HEAD 与构建源码的差异（逐条核对）

`884fdb12` 之后有四个提交（都在构建之后追加）：

| 提交 | 内容 | 是否进入产物 |
|---|---|---|
| `95d9c50e8d` | `product/tools/accept-native-beta2.mjs`，1 file changed, +4/−1：把验收脚本写死的 `0.0.1-beta2` 断言改为比对 `product/versions.json` | **否**。只被验收脚本引用，不在 electron-builder 输入、不在 `app.asar` 内 |
| `36199bda6e` | `product/CURRENT-STATUS.md`、`docs/roadmap/0.0.1.zh.md`、`review/0.0.1-final/*` | **否**。挂载 DMG 核对：`Contents/Resources` 下没有 `review/`、`docs/`、`product/` |
| `876d044695` | 新增 `nisse/packages/host-integration/tests/approval-security.test.mjs`（安全矩阵测试） | **字节层面会进入产物**：该包的 `tests/` 目录被整包复制到 `Contents/Resources/host-integration/tests/`（已从 DMG 挂载确认）。但它是**惰性字节**：`package.json` 的 `main`/`exports` 只指向 `lib/`，`cordis.patch.yml` 按插件名装载 `lib/index.js`，运行时不会加载 `tests/`。**运行时行为与资源不变，产物字节会多一个未被引用的测试文件** |
| `5d02330445` | 本轮审计与 UAT 文档 | **否**。同上，文档不入包 |

结论：**生产代码与运行时行为在 `884fdb12` 与当前 HEAD 之间没有差异**；唯一字节层面的差异是新增的测试文件（不被运行时加载）。两个文件（验收脚本、测试）与全部文档都不改变应用行为。

同时记录一个既有打包问题：`host-integration/tests/`、`src/`、`tsdown.config.ts`、`README*` 被打进了 `Contents/Resources/host-integration/`，属打包 slop（应用不需要这些文件）。修复它会改变打包输入，因此**必须与一次重构建一起做**，登记 0.0.2，不在本轮引入新的产物身份。

## 4. 是否需要重建

**不需要。** 判定标准是"是否有进入产物的代码变化"，本轮为 0。重建的代价与风险：

- `build-macos.sh` 要求启动时至少 8 GiB 可用；本轮磁盘余量约 5.9 GiB，低于守卫阈值，强行重建需要先删除 `.desktop-build`（约 4 GiB）并承担 ENOSPC 中途失败的风险，而 ENOSPC 会留下半写候选并可能影响同机其它进程。
- 重建会产生新的 DMG SHA，必须重跑全部验收（base 15 阶段 + B2 native + 三轮稳定 + 18 门禁），本轮已在该 DMG 上完成。

因此按"最小必要变更"原则保留 `884fdb12` 构建身份，并把两个提交明确记为**非产物差异**。

## 5. 包内容抽查（从 DMG 挂载后核对）

`Contents/Resources/` 存在：`app.asar`、`app.asar.unpacked`、`host-integration/lib/*`（含 `index.js`、`approval-policies.mjs`、`interaction-registry.mjs` 等）、`memory/`（含 `sidecar.mjs`、`runtime/`）、`pet/`（`pet.html`、`bubble.html`、`bubble.css`、`bubble.js` 等）、`voice-worker/VoiceWorker`、`runtime/`、`whale-girl/`。

签名范围：`native-signatures.json` 记录 660 个 native 文件校验 PASS（`codesign` 语义，不含公证）。

## 6. 用户环境未被触碰

- `/Applications/dsh-bot.app` 仍是旧安装：版本 `0.0.1-beta`，bundle `ai.dshbot.app`，**本轮未覆盖、未删除**。
- 验收使用隔离 user-data（`.mvv-build/acceptance-0.0.1-884fdb12/.../user-data`），没有读写 `~/Library/Application Support/dsh-bot` 之外的用户 Profile。
- 真实个人 Hindsight 库未被访问或修改。
- 唯一被影响的用户进程：按用户明确授权优雅退出（`osascript quit`）了此前运行中的 `dsh-bot-uat` 实例，退出后端口 59100 释放，无残留进程。
