# UAT · 桌面与系统集成

对象：同一 DMG（`127551d1…`）。"自动"列来自同一候选的 B2 原生验收（`.mvv-build/acceptance-0.0.1-884fdb12/native/B2-NATIVE-RESULTS.json`），本轮复核了证据与产物身份；"真人"列为本轮状态。

## 1. 自动可测部分（PASS）

| 检查 | 结果 | 细节 |
|---|---|---|
| C0-preconditions | PASS | 端口 59100 空闲、无残留 UAT 进程、单显示器 |
| C0-launch-ready | PASS | LaunchServices 首次尝试即成功；bridge 就绪；Memory 认证健康 PASS |
| C1-bubble-first-show | PASS | 首帧原生气泡 `kind=onboarding`、380×182、layer=1000、onscreen=true；引导后欢迎语原生显示 |
| C2-bubble-above-main | PASS | 主窗 layer 0 / 气泡 layer 1000，气泡在屏内；全屏场景 `BLOCKED-ENVIRONMENT` |
| C3-focus-non-steal | PASS | 气泡出现前后前台应用均为 Finder，未抢焦点 |
| C4-edge-multi-display-geometry | PASS | HID 拖动到右边缘后气泡仍在 visibleFrame 内，最近边距 0 px、中心 155 px |
| C6-snapshot-connection | PASS | 14/14 契约检查（protocolVersion、schema、hostEpoch、seq、identity、sections、desktop presence、v2 events、legacy 端点） |
| C7-exit-restart-cleanup | PASS | 首次退出清理干净、重启成功、hostEpoch 变化；本轮再次实测退出 2–3 s、端口释放、descriptor 清理、无残留进程 |
| 打包资源完整性 | PASS | `native-signatures` 660 文件；`app.asar`、`host-integration/lib`、`memory/`、`voice-worker/VoiceWorker`、`pet/*`、`runtime/` 均在位 |
| 签名 | PASS（ad-hoc） | `codesign --verify --deep --strict` PASS；Gatekeeper 首开 `BLOCKED-EXTERNAL`（未公证） |

## 2. 本轮新增观察

**D-01：从只读 DMG 挂载卷直接运行会挂起。** 进程存在但没有任何 Electron helper、不产生 `bridge.json`、不写 user-data；从磁盘复制后同一 App 3 秒内就绪。属 macOS 常规使用约束（应先拖入"应用程序"），但需要在交付说明里写清楚，否则用户会误判为启动失败。定级 P3。

## 3. 需要真人的部分（未测）

| 项 | 状态 | 原因 |
|---|---|---|
| TCC 授权（麦克风/辅助功能/屏幕录制） | `BLOCKED-EXTERNAL` | 系统对话框必须真人点击 |
| 物理鼠标穿透 | `BLOCKED-EXTERNAL` | 需要真实指针穿过气泡 |
| Spaces 切换 | `BLOCKED-EXTERNAL` | 需要真人切 Space |
| 多显示器与负坐标 | `BLOCKED-ENVIRONMENT` | 本机单屏 |
| 全屏窗口下的气泡 | `BLOCKED-ENVIRONMENT` | 自动全屏探测未成功（记录在 C2） |
| Dock / 菜单栏 / 通知 / 右键菜单 | `NOT-TESTED` | 需要真人观察外观与交互 |
| 桌宠拖动、双击打开正确会话 | 部分 PASS | HID 拖动几何 PASS；双击导航在 web boot 阶段 PASS（`sessionId=16b9d0d7…`），物理双击手感需真人 |
| 皮肤、动画、人格 | `NOT-TESTED` | 视觉项，需真人 |

## 4. 结论

自动可测的桌面集成全部 PASS，且与本轮真实 Provider/记忆验收使用同一 DMG。物理交互与 TCC 仍需用户在本机完成，未用自动化替代。


## 5. 最终候选（42052107）复验

同一 DMG（`a97fb231…`）上重跑 B2 native，**9/9 PASS**，其中 C5（缺少 Memory 时的显式诊断）从旧候选的 `BLOCKED-ENVIRONMENT` 变为 **PASS**：本轮捕获到 `/memory/i`、`/hindsight/i`、`/missing/i` 关键词且 `claimedReady=false`。

其余自动项（C1 气泡首显、C2 层级、C3 焦点不抢、C4 边缘几何、C6 契约 14/14、C7 退出重启）保持 PASS。物理交互与 TCC 仍为人工项，未用自动化替代。
