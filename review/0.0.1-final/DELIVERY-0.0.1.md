# dsh-bot 0.0.1 交付与验收交接

候选身份（最终）：源码 = 构建 = 构建时 HEAD `625416e3f7cba1817bcd4d9900852780c542cd86`，DMG `dsh-bot-0.0.1-625416e3-mac-arm64-unsigned.dmg`，SHA-256 `2cd451e6f99ded685ea1d25c3feedc47f5a12c5bb9a207fdd335e69b5158c54d`，702,198,085 B，`app.asar` SHA-256 `d72c32e71e5d87cc9aaa18f5e27175a22f3db5d00da80c4b560f540502818937`。本轮在上一候选基础上修复了丢弃输入循环、播放尾音 barge 误判、慢 ASR 迟到草稿、退出误报语音连接失败、TTS 空片段，以及“前台显示完全权限但后台被收窄”的权限不一致；旧候选已按“只保留最新”清理。当前事实入口是 [product/CURRENT-STATUS.md](../../product/CURRENT-STATUS.md) §0。

## 1. 已完成并通过验证（E 层）

| 检查 | 结果 | 证据位置 |
|---|---|---|
| 统一本地入口 | `verify-local.sh` exit 0：Node 416/416、Vitest 612 passed + 2 显式 skip、Python 107/107、typecheck 5/5、build 9/9、dev-doctor PASS | `.mvv-build/evidence/verify-local.log` |
| 生产构建与打包 | `build-macos.sh` exit 0，`PASS packaged source identity: 625416e3…`，`dshBuildDirty=false` | `.mvv-build/evidence/build-macos.log`、`macos-build.json` |
| 原生 15 阶段验收 | base `15/15 PASS`（含 LaunchServices 首启、Bridge、Web boot 与同会话导航、Memory 写入/跨会话/重启召回、两次 shutdown、descriptor 清理） | `.mvv-build/acceptance-final/base-RESULTS.json` |
| B2 原生检查 | `9/9 PASS`（含 C5 缺 Memory 负向诊断；首次尝试成功） | `.mvv-build/acceptance-final/native/B2-NATIVE-RESULTS.json` |
| 三轮稳定性 | 3/3 轮 PASS，`firstAttemptSuccesses=3`，同一 DMG SHA | `.mvv-build/acceptance-final/native/stability/summary.json` |
| 自动化门禁 | `18/18 PASS, 0 FAIL`，`artifactVerified=true`；边界 16 环境 / 8 外部 / 1 延期 | `.mvv-build/acceptance-final/gate-map.json` |
| D-02 修复 | onboarding 期间阻塞型审批不再被 `working()` 吞掉；`bubble-visibility.spec.ts` 4 项（含回归） |
| 丢弃输入循环修复 | 已废弃草稿不再留在 v2 投影；丢弃后气泡立即关闭、同一 capture 不再重弹；见 [RUNTIME-FIXES.md](RUNTIME-FIXES.md) |
| 语音运行时修复 | 播放结束后不再生成 barge 候选；hold drain 6 s；瞬时 Host 断流不再报错；TTS 纯标点/分句残留不再发空请求 | [RUNTIME-FIXES.md](RUNTIME-FIXES.md) |
| 权限前后台一致 | Bot 设置新增“权限档位”，托管块按用户选择应用；冷启动不再强制收窄 | `apps/desktop/src/bot-settings-page.ts`、`permission-preset.test.mjs` | `apps/desktop/tests/bubble-visibility.spec.ts` |
| ask-once 治理 | 定时窗口授权 fail-closed 退役：设置页禁用并说明、决策层不再放行、仅保留精确匹配 grant；`approval-security.test.mjs` 6 项 | `nisse/packages/host-integration/tests/approval-security.test.mjs` |
| 签名范围 | `codesign` 660 native files PASS；Gatekeeper 首开 `BLOCKED-EXTERNAL`（未公证，符合预期） | `.mvv-build/evidence/native-signatures.json` |

## 2. 未完成项（如实分类）

### 2.1 BLOCKED-EXTERNAL：需要你的 Key、麦克风与授权

1. **真实 Provider**：LLM 已用用户配置的真实 Provider 完成 6 轮实测（PASS，见 [UAT-APPROVAL.md](UAT-APPROVAL.md)）；DashScope **语音** Key 未做真实链路（真人语音项仍阻塞）。
2. **真人语音十轮**：外放回声、蓝牙耳机、连续十轮、抢话、TTS 播放中打断、录音取消、网络中断恢复、欢迎语回采——需要真人与真麦克风。
3. **TCC 授权**：麦克风、辅助功能、屏幕录制由系统设置授予；C5 的 GUI 诊断对话框在无头环境不可读。
4. **真实个人 Hindsight 库**：已在完整备份（476 MiB）后于真实库完成写入 → 退出 → 重启 → 新会话召回（PASS）；随后依你的明确授权删除唯一一条精确匹配的测试事实 `蓝色鲸鱼-884fdb12`（`deleted=1, remaining=0`，库总量 73 → 72，复搜 0 命中，配置字节级还原），见 [UAT-HINDSIGHT.md](UAT-HINDSIGHT.md) 与 [HINDSIGHT-CLEANUP.md](HINDSIGHT-CLEANUP.md)。
5. **物理交互**：鼠标穿透、Spaces、多显示器（本机单屏，C4 已用 HID 拖动覆盖边缘几何）。

### 2.2 BLOCKED-ENVIRONMENT：本机环境限制

- Gatekeeper 首次打开（未公证产物，系统策略要求人工放行）。
- 真实网络故障/代理矩阵（需在系统级代理与断网条件下操作）。
- 多显示器与负坐标窗口场景。

### 2.3 DEFERRED：明确不在 0.0.1

- Developer ID 签名、公证、正式更新源（R 层，计划 0.1.0）。
- `verify-translation-pairing` 的 10 篇 zh-only 文档英文对。
- `verify-repository-references` 的策略适配（状态索引要求记录提交身份，与上游规则冲突）。
- 审批与 TTS 的所有权整改（0.0.2 第一优先，均有 P2 级证据）：审批气泡双写者治理、legacy grant 端点与 v2 决议路径统一（`confirmExact` 目前只由客户端断言）、"始终允许"两步确认与撤销的产品面收口、TTS 播报双状态机。
- 打包瘦身与白名单：`host-integration/tests`（约 296 KB）与 `src`/`README*` 仍随包发布；5 处构建机绝对路径残留在客户端 bundle 注释（P3）。
- `nisse/packages/host-integration/lib/` 源码位于被忽略目录的布局整改。

## 3. 真人验收清单（按顺序执行，全部针对上面同一个 DMG）

准备工作：退出所有正在运行的 dsh-bot（固定端口 59100 必须空闲）；记录当前 `/Applications/dsh-bot.app` 的版本以便回滚。

1. **安装与首次打开**：双击 DMG，把 `dsh-bot.app` 拖入 `/Applications`；首次打开若被 Gatekeeper 阻止，用"系统设置 → 隐私与安全性 → 仍要打开"放行（不要关闭 Gatekeeper）。确认欢迎页出现、可登录或跳过。
2. **欢迎语**：确认启动后听到欢迎语；不说话时不应提交任何输入。
3. **麦克风与音量**：在系统设置授予麦克风权限；按住麦克风按钮说话，确认音量条随声音变化、松手后文字上屏。
4. **收音模式**：分别验证 hold（按住说话、松手提交）、toggle（点击开始/结束）、always（显式开启；普通输入需确认）。确认未启用时不提交。
5. **短回答与欢迎语回采**：欢迎语结束后立即以及 8–11 秒内分别说"你好""我在""想聊什么""是""否""不要停，继续讲""停一下，然后写小作文"，确认都能提交；外放时完整回声不应提交。
6. **连续对话十轮**：连续十轮问答，中途插话，确认无意外"已停止"、被打断的播报与新输入对应正确。
7. **真实任务与审批**：让 Bot 写文件或执行命令；确认执行前弹出审批；分别测试"允许一次""拒绝""始终允许"，确认拒绝后不执行、始终允许可撤销。
8. **问答交互**：让 Bot 提出单选、多选、自由文本问题，分别用气泡点击和语音回答，确认不会变成新任务。
9. **任务队列与停止**：提交多个任务，查看/修改/删除/确认队列；用"停止播报"和"停止任务"分别验证二者不同。
10. **设置按组件生效**：任务进行中修改人格、模型 Key、皮肤、语音配置、记忆开关，确认只有所属组件更新，任务与审批不丢。
11. **记忆**：保存一条可检索事实，开新会话并退出重启后提问，确认能语义召回；未保存内容不应被说成记得。
12. **退出与重启**：从 Dock/菜单栏退出，确认无残留进程、端口与 descriptor；重启后状态正常。
13. **系统集成**：验证 Dock、菜单栏、双击桌宠打开正确会话、拖动、皮肤、通知送达、鼠标穿透与 Spaces。

每项记录：日期、使用的麦克风/耳机、外放或耳机、代理状态、Provider、App 版本、结果与截图。任何一项失败都按 FAIL 记录，不要用"基本可用"代替。

## 4. 数据备份与回滚

- **安装前备份**：`~/Library/Application Support/dsh-bot`（含 `dsh-home`、`bot/`、`memory/`、`profiles/`）与 `~/.dsh`（如果存在）。建议 `ditto` 整目录复制到外部位置，不要原地改名。
- **回滚到上一版**：保留 `/Applications/dsh-bot.app` 的旧副本或旧 DMG。本轮的旧候选是 `dsh-bot-candidates/closure-40be8ef8/`（beta2，702,290,843 B，SHA-256 `10db0f13…`）与 `0.0.1-beta-f801a59b`（记录中的回滚候选）。回滚步骤：退出应用 → 用旧 App 替换 `/Applications/dsh-bot.app` → 恢复对应 user-data 备份 → 启动确认。
- **数据兼容**：本轮没有改动 user-data 目录结构、Session 格式或 Hindsight bank 身份；版本升级只改产品版本号。`product/versions.json` 的 memory/voice 锁摘要未变。
- **不要**删除旧 tag、旧 Release 或旧 DMG；不要覆盖 `/Applications` 之外的历史 App 副本。

## 5. 复现命令（Apple Silicon macOS 14+，干净检出）

```bash
npx --yes pnpm@11.28.5 install --frozen-lockfile
node product/tools/verify-upstream.mjs
bash product/tools/verify-local.sh
bash product/tools/build-macos.sh
bash product/tools/accept-beta2-macos.sh <abs-path-to-dmg> .mvv-build/evidence/macos-build.json <out-dir>
node product/tools/stability-beta2.mjs --dmg <abs-path-to-dmg> --manifest .mvv-build/evidence/macos-build.json --run <out-dir>/native/stability --rounds 3
node product/tools/gate-map.mjs --evidence <out-dir> --verify-log .mvv-build/evidence/verify-local.log --verify-exit-code 0 --native <out-dir>/native/B2-NATIVE-RESULTS.json --accept <out-dir>/base-RESULTS.json --stability <out-dir>/native/stability/summary.json --dev-doctor <out-dir>/tooling/dev-doctor.json --manifest .mvv-build/evidence/macos-build.json --source-commit <built-commit>
```

`accept-beta2-macos.sh` 要求 127.0.0.1:59100 空闲且不会杀死任何其他 DSH 进程；验收脚本的源码身份校验要求当前 `git rev-parse HEAD` 等于构建清单的 `sourceCommit`，因此复跑验收时应在该提交上执行。
