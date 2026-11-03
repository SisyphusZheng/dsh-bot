# 交付产物身份复核（0.0.1 最终候选 625416e3）

本轮在运行时缺陷修复后**重新构建**并重新验收。产物与源码绑定在同一提交上；构建后的提交只允许文档/证据。

## 1. 身份总表

| 项 | 值 | 复核方式 |
|---|---|---|
| 最终仓库 HEAD | `625416e3f7cba1817bcd4d9900852780c542cd86` | `git rev-parse HEAD` |
| 最终 tree | `ce3535e79b5b80bc2f663009596ffae3450ffed4` | `git rev-parse HEAD^{tree}` |
| 分支 | `work/0.0.1-release` | `git rev-parse --abbrev-ref HEAD` |
| DMG 构建源码 | `625416e3f7cba1817bcd4d9900852780c542cd86`（= 构建时的 HEAD） | `macos-build.json.sourceCommit` + asar `dshBuildCommit` + `PASS packaged source identity` |
| DMG 文件 | `dsh-bot-0.0.1-625416e3-mac-arm64-unsigned.dmg` | 交付副本见 §2 |
| DMG SHA-256 | `2cd451e6f99ded685ea1d25c3feedc47f5a12c5bb9a207fdd335e69b5158c54d` | `shasum -a 256`（构建输出与交付副本一致） |
| DMG 大小 | `702,198,085 B` | `stat -f %z` |
| app.asar SHA-256 | `d72c32e71e5d87cc9aaa18f5e27175a22f3db5d00da80c4b560f540502818937` | 从 DMG 挂载后重算 |
| 产品版本 | `0.0.1` | `CFBundleShortVersionString` + asar `package.json.version` |
| Runtime 版本 | `0.2.1-rc.3` | `product/versions.json`、`apps/cli/package.json`、dev-doctor |
| Bundle 标识 | `ai.dshbot.app` | `CFBundleIdentifier` + asar `dshDesktopAppId` |
| 打包源码是否干净 | `dshBuildDirty=false` | asar `package.json` |
| 签名 | ad-hoc；`codesign --verify --deep --strict` PASS | 验收 `native-signatures` 阶段 |
| Gatekeeper | 未公证 → 首开 `BLOCKED-EXTERNAL` | `native-signatures.json` |
| 源码/产物差异 | 构建提交 `625416e3` 之后的提交只改文档与仓库元数据：`README.md`、`README.zh.md`、`README.i18n.yaml`、`docs/demo/dsh-bot-0.0.1-demo.mp4`、`product/CURRENT-STATUS.md`、`review/0.0.1-final/**`、`product/upstream-allowlist.json`（仅用于 `verify-upstream` 的上游校验清单，不进入 App 产物）。`git diff --name-only 625416e3 HEAD` 不含 `apps/`、`packages/`、`nisse/` 运行时代码，也不含任何打包输入 | `git diff --stat 625416e3 HEAD` |

## 2. 交付位置

- DMG 与证据：`~/Documents/projects/dsh-bot-candidates/0.0.1-stable-625416e3/`
  - DMG、`DMG-SHA256.txt`、`macos-build.json`、`native-signatures.json`、`base-RESULTS.json`、`B2-NATIVE-RESULTS.json`、`stability-summary.json`、`gate-map.json`、`dev-doctor.json`、`a3-memory-build.json`、`input-binding.json`、`summary.json/md`
- 构建输出原位：`apps/desktop/.desktop-build/targets/mac-arm64/unsigned-artifacts/dsh-bot-0.0.1-625416e3-mac-arm64-unsigned.dmg`
- 验收证据（构建机）：`/tmp/dsh-accept-wt3/.mvv-build/acceptance-final/`（见 §4）
- 上一候选 `0.0.1-stable-273becab` 与更早的 `0.0.1-final-884fdb12` 已按“只保留最新”清理；旧版回滚镜像仍在 `~/Documents/projects/nisse/dist/rc3-closure/dsh-bot-0.0.1-beta-mac-arm64-unsigned.dmg`（SHA `6dc0db38…`）。

## 3. 验收环境说明（重要、非产品缺陷）

首次在仓库路径（`~/Documents/projects/dsh-bot-final`）下重跑验收时，应用启动停在 macOS 的 **"想访问'文稿'文件夹"** TCC 提示，bridge 未出现、验收失败。定位结论：

- 应用本身正常：把 `--user-data-dir` 指向 `/tmp` 后 3 秒出现 bridge（本轮实测）。
- 原因：验收脚本把 user-data 放在 `~/Documents/...` 下，而新的 ad-hoc 签名属于新的 TCC 身份，系统因此重新询问 Documents 访问权。
- 处理：在 `/tmp/dsh-accept-wt3`（同一提交 `625416e3` 的独立 worktree）中运行验收，user-data 不在 Documents，TCC 不再触发；源码与产物身份不变，证据有效。
- 交付注意：**验收/开发请把 user-data 放在 Documents 之外，或首次运行在系统提示中点"允许"**。

## 4. 包内容抽查

`Contents/Resources/`：`app.asar`、`app.asar.unpacked`、`host-integration/`、`memory/`、`pet/`、`runtime/`、`voice-worker/`、`whale-girl/`、`licenses.html` 等；无 `review/`、`product/`、`docs/`；无凭据、无 Profile、无私人记忆。打包卫生问题（内嵌构建路径、附带 tests/src）见 [PACKAGING-SECURITY.md](PACKAGING-SECURITY.md)。

## 5. 是否需要重建

**不需要。** 本轮重建已把运行时修复纳入产物，验收在构建提交 `625416e3` 上完成；其后只有文档/证据提交，不进入产物。任何后续**生产源码**改动都必须重新建立身份并重跑受影响验收。
