# 交付产物身份复核（0.0.1 最终候选 42052107）

本轮在源码修复后**重新构建**并重新验收。产物与源码现在绑定在同一提交上，不再存在"后构建提交"差异。

## 1. 身份总表

| 项 | 值 | 复核方式 |
|---|---|---|
| 最终仓库 HEAD | `42052107ccf78513d904e09be6e61d79b5518abb` | `git rev-parse HEAD` |
| 最终 tree | `c8eef4426af732ed5ae262ccfa327b7f9863e2f4` | `git rev-parse HEAD^{tree}` |
| 分支 | `work/0.0.1-release` | `git rev-parse --abbrev-ref HEAD` |
| DMG 构建源码 | `42052107ccf78513d904e09be6e61d79b5518abb`（= 最终 HEAD） | `macos-build.json.sourceCommit` + asar `dshBuildCommit` + `PASS packaged source identity` |
| DMG 文件 | `dsh-bot-0.0.1-42052107-mac-arm64-unsigned.dmg` | 交付副本见 §2 |
| DMG SHA-256 | `a97fb231ffe4842c3123d3f87a28dec60ca5e73625394fd337b9eb585ec15041` | `shasum -a 256`（构建输出与交付副本一致） |
| DMG 大小 | `702,295,947 B` | `stat -f %z` |
| app.asar SHA-256 | `8fc4f57771330ab8025cb27678f3d1de9e0cdb4f11f23b07e481edb641bebaef` | 从 DMG 挂载后重算 |
| 产品版本 | `0.0.1` | `CFBundleShortVersionString` + asar `package.json.version` |
| Runtime 版本 | `0.2.1-rc.3` | `product/versions.json`、`apps/cli/package.json`、dev-doctor |
| Bundle 标识 | `ai.dshbot.app` | `CFBundleIdentifier` + asar `dshDesktopAppId` |
| 打包源码是否干净 | `dshBuildDirty=false` | asar `package.json` |
| 签名 | ad-hoc；`codesign --verify --deep --strict` PASS | 验收 `native-signatures` 阶段 |
| Gatekeeper | 未公证 → 首开 `BLOCKED-EXTERNAL` | `native-signatures.json` |
| 源码/产物差异 | **产物 = 构建提交** `42052107`；其后的 `f808f3a502` 只改 `product/CURRENT-STATUS.md` 与 `review/0.0.1-final/*`（12 files, +236/−127），`git diff --name-only 42052107 HEAD` 中无任何 `apps/`、`packages/`、`nisse/`、`product/` 生产路径 | `git diff --stat 42052107 HEAD` |

## 2. 交付位置

- DMG 与证据：`~/Documents/projects/dsh-bot-candidates/0.0.1-stable-42052107/`
  - DMG、`DMG-SHA256.txt`、`macos-build.json`、`native-signatures.json`、`base-RESULTS.json`、`B2-NATIVE-RESULTS.json`、`stability-summary.json`、`gate-map.json`、`dev-doctor.json`、`a3-memory-build.json`、`input-binding.json`、`summary.json/md`
- 构建输出原位：`apps/desktop/.desktop-build/targets/mac-arm64/unsigned-artifacts/dsh-bot-0.0.1-42052107-mac-arm64-unsigned.dmg`
- 验收证据（构建机）：`/tmp/dsh-accept-wt/.mvv-build/acceptance-final/`（见 §4）
- 上一候选（保留、未覆盖）：`dsh-bot-candidates/0.0.1-final-884fdb12/`，SHA `127551d1…`。它**不含**本轮 D-02/ask-once 修复，已被本候选取代；保留用于回滚与历史核对。

## 3. 验收环境说明（重要、非产品缺陷）

首次在仓库路径（`~/Documents/projects/dsh-bot-final`）下重跑验收时，应用启动停在 macOS 的 **"想访问'文稿'文件夹"** TCC 提示，bridge 未出现、验收失败。定位结论：

- 应用本身正常：把 `--user-data-dir` 指向 `/tmp` 后 3 秒出现 bridge（本轮实测）。
- 原因：验收脚本把 user-data 放在 `~/Documents/...` 下，而新的 ad-hoc 签名属于新的 TCC 身份，系统因此重新询问 Documents 访问权。
- 处理：在 `/tmp/dsh-accept-wt`（同一提交 `42052107` 的独立 worktree）中运行验收，user-data 不在 Documents，TCC 不再触发；源码与产物身份不变，证据有效。
- 交付注意：**验收/开发请把 user-data 放在 Documents 之外，或首次运行在系统提示中点"允许"**。

## 4. 包内容抽查

`Contents/Resources/`：`app.asar`、`app.asar.unpacked`、`host-integration/`、`memory/`、`pet/`、`runtime/`、`voice-worker/`、`whale-girl/`、`licenses.html` 等；无 `review/`、`product/`、`docs/`；无凭据、无 Profile、无私人记忆。打包卫生问题（内嵌构建路径、附带 tests/src）见 [PACKAGING-SECURITY.md](PACKAGING-SECURITY.md)。

## 5. 是否需要重建

**不需要。** 本轮重建已把全部源码修复纳入产物，验收在构建提交 `42052107` 上完成；其后只有文档/证据提交（`f808f3a502`），不进入产物。任何后续**生产源码**改动都必须重新建立身份并重跑受影响验收。
