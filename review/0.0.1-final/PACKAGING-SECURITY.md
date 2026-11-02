# 打包安全检查（0.0.1 最终候选）

对象：`dsh-bot-0.0.1-42052107-mac-arm64-unsigned.dmg`，SHA-256 `a97fb231ffe4842c3123d3f87a28dec60ca5e73625394fd337b9eb585ec15041`，`app.asar` SHA-256 `8fc4f57771330ab8025cb27678f3d1de9e0cdb4f11f23b07e481edb641bebaef`。扫描方式：挂载 DMG 后对 `Contents/Resources` 与 `app.asar` 做二进制模式匹配，并对包内文件做清单检查。

## 1. 结论

**未发现真实凭据、访问令牌、私人 Profile、真实个人记忆或私有日志被分发。** 存在两项**非敏感**的打包卫生问题（内嵌构建机绝对路径、多余源码/测试文件），均记录为 0.0.2 Packaging Cleanup，不阻断 0.0.1。

## 2. 检查项与结果

| 检查 | 结果 |
|---|---|
| OpenAI 风格密钥（`sk-…` ≥32） | 0 命中 |
| Bearer 令牌字面量（≥32 字符） | 0 命中 |
| `DASHSCOPE_API_KEY=<值>` 形式 | 0 命中 |
| PEM 私钥块 | 1 命中 → **误报**：加密库 `importPKCS8()` 里用于校验 PEM 头的字符串常量 `-----BEGIN PRIVATE KEY-----` |
| AWS Access Key（`AKIA…`） | 1 命中 → **误报**：命中位于一段 base64 二进制数据内部（`AFFDQELIARB…`），不是密钥 |
| 构建机绝对路径（`/Users/<name>/…`） | **5 处真实命中**（见 §3） |
| `.credentials*` / `bridge.json` / `*.sqlite` / `runtime.json` 等运行时私有文件 | 未发现 |
| `review/`、`product/`、`docs/` 是否入包 | 未入包（`Resources` 下无这些目录） |
| 崩溃/私有日志 | 未入包 |
| 第三方许可 | `licenses.html`、`pet/THIRD_PARTY_NOTICES.txt` 存在 |

## 3. 非敏感卫生问题

### 3.1 客户端 bundle 内嵌构建机绝对路径（P3）

`app.asar` 内有 5 处唯一的 `//#region dsh-css:/Users/zhengzhi/Documents/projects/dsh-bot-final/packages/client/...` 形式的 bundler region 注释。它们暴露构建机用户名与本地工作树路径，**不包含密钥或数据**。

- 根因：客户端的 bundler（tsdown/esbuild 路径）在 `//#region` 注释里写入源文件绝对路径。
- 影响：信息暴露（内部路径/用户名），不影响功能与安全边界。
- 修复：0.0.2 在打包时把 region 注释里的源路径改写为相对路径或剥离。修复需要重构建，本轮不做。

### 3.2 `host-integration` 整包被复制进 App（P3）

`Contents/Resources/host-integration/` 除运行时需要的 `lib/`、`cordis.patch.yml`、`package.json` 外，还包含 `tests/`（约 296 KB）、`src/`、`README*.md`、`tsdown.config.ts`。这些都是公开/内部源码与测试，无敏感内容，但属于打包瘦身项。

- 影响：体积与信息面略增，无功能影响。
- 修复：0.0.2 用显式打包白名单替代整目录复制；本轮不改打包配置（避免与 0.0.1 产物身份再次变化）。

## 4. 与旧候选的关系

旧候选 `884fdb12`（SHA `127551d1…`）的同类扫描结论相同：无凭据/私人数据，同样存在上述两项卫生问题。最终候选 `42052107` 的扫描已单独重跑，未沿用旧结论。

## 5. 签名与分发边界

- ad-hoc 内部签名；`codesign --verify --deep --strict` PASS（原生验收的 `native-signatures` 阶段）。
- 未公证：Gatekeeper 首次打开属 `BLOCKED-EXTERNAL`，验收未关闭 Gatekeeper、未删除 quarantine 属性。
- 本轮扫描**不代表**公开发行准备就绪；R 层仍为 NOT-STARTED。

## 6. 未覆盖

- 客户端 bundle 之外的 `.framework`/`.dylib` 二进制未逐个做熵/字符串审查（只有文件级签名校验）。
- 未做 SBOM 级别的依赖清单审计；第三方许可清单已随包分发。
- 未检查 0.0.2 新增的打包白名单（尚未实现）。
