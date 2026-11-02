# dsh-bot 0.0.1 架构地图（Phase 0 审计，只读）

审计对象：工作树 `/Users/zhengzhi/Documents/projects/dsh-bot-final`，分支 `work/0.0.1-release`，HEAD `7bb579554f0ece319d6e77e916feafa147ae06c2`（tree `4751b55f05a8a9590dc48ffdca0779f121f84f22`），产品 `0.0.1-beta2`，Runtime DeepSeek Harness `0.2.1-rc.3`。

本文是架构事实报告，不是修复方案；范围依据任务书 §2 与 `docs/roadmap/{0.0.1.zh.md,LOCAL-0.0.1.zh.md,CHIEF-0.0.1.md}`，当前状态只引用 `product/CURRENT-STATUS.md`。只写每模块的 KEEP/REFACTOR/MERGE/REMOVE 决策，不写实施步骤。

## 0. 审计口径

方法：只读源码阅读（read/grep/glob + 少量 `ls`/`wc`/只读 git 查询），未运行 build、install、test、任何写入型 git 命令，未修改产品源码、文档或任务书。

证据等级：`代码事实` = 我实际读到的文件与行；`由代码推出` = 依据已读代码的必然推论（文中已注明）；`UNVERIFIED` = 仅凭源码无法确认（集中在 §6）。不引用任何未读文件、不引用历史聊天记忆、不引用 `review/` 中未打开的证据文件。

行号口径：一律按本 HEAD 的 blob 内容计数（`git show HEAD:<path>` 复核）；`a.ts:12-30` 表示该范围的两端都读过。审计期间工作树并非 HEAD 原样：其他 Phase 0/1 成员正在并发修改 `apps/desktop/src/{main,bot-runtime,bot-settings-model}.ts`、`nisse/packages/host-integration/lib/{index,conversation-service}.mjs`、`product/tools/dev-doctor.mjs`，并新增 `apps/desktop/src/{product-identity,launch-settings}.ts` 与三个对应测试文件；本文所有事实与行号描述的是 HEAD `7bb579554f`，这些未提交改动不在本文的判定范围内（其中 D6/U6 的“版本由 Desktop 解析并下传”正在被该并发工作修掉）。

## 1. 运行时拓扑

### 1.1 进程树

实际存在 6 类进程：Electron Main、DSH Host（Electron 以 Node 模式启动的子进程，内含 DSH runtime、Host Integration 与 DSH web server）、Hindsight 服务（PyInstaller 二进制）、Memory sidecar（Node）、Pipecat VoiceWorker（Python 3.12.13），以及 Hindsight 内部由 pg0 拉起的 PostgreSQL；另有 5 类渲染层（主窗口 Web、Pet、Bubble、Welcome/更新/强制更新浮层、Platform 内嵌 `WebContentsView`）。

```
Electron main (apps/desktop/lib/main.js ← src/main.ts)
├─ DSH Host  [stdio ipc + stdout/stderr pipes]        apps/desktop-host/lib/index.js
│   ├─ DSH runtime (runProfile('desktop'), 127.0.0.1:0)
│   │   └─ Host Integration plugin (nisse-host-integration) → loopback HTTP bridge
│   ├─ DSH web server（API/SSE；静态 dist 由 Electron 直接服务）
│   └─ plugin/tool subprocesses (bash、终端等，默认未挂载 MCP/CUA)
├─ MemoryRuntime
│   ├─ /bin/bash run-server.sh → exec HindsightAPI (PyInstaller)
│   │   └─ pg0 embedded PostgreSQL
│   └─ Electron-as-Node → memory/sidecar.mjs（Hindsight MemoryAdapter HTTP）
├─ ProductPet (pet-runtime.ts)
│   ├─ pet 静态/offer 代理 HTTP server (127.0.0.1:0)
│   ├─ BrowserWindow: pet renderer    (resources/pet/pet.html)
│   ├─ BrowserWindow: bubble renderer (resources/pet/bubble.html)
│   └─ VoiceWorkerSupervisor → Pipecat VoiceWorker (127.0.0.1:8765)
├─ BotConfigServer (127.0.0.1:59100)
├─ BrowserWindow: 主窗口 (dsh-app://app/) — DSH UI 与 Bot 设置入口
├─ BrowserWindow: welcome / update / mandatory-update / policy-login
└─ WebContentsView: Platform 账号页 (platform-view.ts)
```

### 1.2 Electron Main

入口 `apps/desktop/src/main.ts:1584`（`app.whenReady().then(main)`），打包后 `apps/desktop/lib/main.js`（`apps/desktop/scripts/electron-builder-config.mjs:160-161`）。

身份先于一切：`app.setName('dsh-bot')` 与独立 userData（`main.ts:1578-1580`），单实例锁 `claimDesktopSingleInstance`（`main.ts:1582`）通过后才启动主流程。

职责是壳层：单实例、窗口与原生层级、Dock/托盘/菜单/快捷键、更新、登录 shell 探测、`dsh-app://` 协议，以及创建并关闭 Host、Memory、VoiceWorker、ConfigServer 四个产品服务；产品业务裁决不在这一层（见 §3）。

关闭由 `app.on('before-quit')`（`main.ts:1480`）与 `finishQuit`（`main.ts:1460-1478`）承担，细节见 §1.11。

### 1.3 DSH Host 进程

由 `DesktopHostProcess.start`（`apps/desktop/src/host-process.ts:186`）创建：`spawn(node, ['--expose-internals', entry, runtimeDir, projectDir, primaryRuntime, ...pnpm], { stdio: ['ignore','pipe','pipe','ipc'] })`（`host-process.ts:188-201`），入口 `<resources>/dsh/node_modules/@deepseek-ai/dsh-desktop-host/lib/index.js`（`host-process.ts:188`），环境注入 `ELECTRON_RUN_AS_NODE=1`（`apps/desktop/src/node-environment.ts:11-16`）。

生命周期由 `DesktopBackendController` 串行管理（`apps/desktop/src/backend-controller.ts:60-136`，`main.ts:654` 创建）：并发 start 共享一次 attempt，stop/close 先取消在途准备再清理。

Host 内部（`apps/desktop-host/src/index.ts:18-48`）用 `loadProfileDirectory('dsh', projectDir, installAnchor)` 读 desktop profile，再 `runProfile({ profile:'desktop', args:['--no-open','--host','127.0.0.1','--port','0'] })`；就绪后把 `{type:'ready', url, injections}` 经 IPC 回给 Electron（`index.ts:104`）。

Host 的关闭协议：Electron 发 `{type:'shutdown'}`，Host 侧 `stop()` 执行 `await running?.shutdown.shutdown(0)` → `send({type:'shutdown-complete'})` → `process.disconnect()`（`desktop-host/src/index.ts:52-58`），随后 Electron 侧按 10s / SIGTERM 5s / SIGKILL 5s 升级（`host-process.ts:288-308`）。

### 1.4 Host Integration bridge（DSH 进程内的第二个 HTTP 服务）

`nisse/packages/host-integration/lib/index.js:166 apply(ctx, config)` 是 cordis 插件入口，`inject = ['agents','permissionPresets','approval']`（`index.js:24`）声明它需要的运行期 DSH 服务。

它在 127.0.0.1 随机端口起 HTTP server（`index.js:1453`、`:1906`），把 `{fixture, contractVersion, protocolVersion, hostEpoch, snapshotSeq, pid, port, token, startedAt, workspaceDir, ...}` 写入 `<DSH_HOME>/bot/bridge.json` 并 chmod 0600（`index.js:1908-1926`）。

鉴权：`Authorization: Bearer <token>`，SSE 额外允许 `?token=`（`index.js:1459-1461`）；`/health` 只回最小诊断（`index.js:1456`）。

端点分两代：v2 为 `/v2/snapshot`（`index.js:1465`）、`/v2/events`（`:1469`）、`/v2/stream`（`:1476`）、`/v2/receipt`（`:1491`）、`/v2/command`（`:1498`）；legacy 为 `/task-state`（`:1534`）、`/approval`（`:1693`）、`/interactions`（`:1725`）、`/questions/answer`（`:1729`）、`/cancel`（`:1766`）、`/voice/turn`（`:1819`）、`/events`（`:1874`）、`/config`（`:1643,1656`）、`/persona`（`:1568`）、`/policies`（`:1683`）、`/memory/*`（`:1597`）、`/task/recovery`（`:1532`）、`/sessions/create`（`:1622`）。

关闭是单一 effect：`ctx.effect?.(() => async () => { ... sse 关闭 → server.close() → unlink(bridge.json) → conversation/registry/handle dispose → store close })`（`index.js:1946-1961`），即 Host 进程退出路径上唯一的 bridge 清理点。

### 1.5 DSH Web 服务与主窗口

DSH web server 由上游 `@deepseek-ai/dsh-host-webserver` 提供（`apps/desktop-host/package.json` 依赖），端口在 `ctx.webServer`，Host 用 `ctx.connection.authenticatedUrl(...)` 生成带凭据 URL（`desktop-host/src/index.ts:102-104`）。

主窗口静态资源直接读打包的 `resources/dsh/node_modules/@deepseek-ai/dsh-web-frontend/dist`，其余请求带 cookie 转发给 Host（`main.ts:876-889`，`apps/desktop/src/web-document.ts:17` 起）。

`dsh-app://` 协议在 ready 之前注册为 privileged scheme（`main.ts:142`），主窗口 URL 是 `dsh-app://app/`（`main.ts:610`、`loadURL` 于 `:642`）；`backend.host` 未就绪时非静态请求返回 503（`main.ts:885-887`）。

因此“Web/browser surface”不是独立进程，而是 Host 内 web server + Electron 自定义协议的组合；Platform 账号页另走 `WebContentsView`（`apps/desktop/src/platform-view.ts:138,171`）。

### 1.6 Pet 渲染层与 Bubble 渲染层

`ProductPet.start`（`apps/desktop/src/pet-runtime.ts:314`）先起 pet 专用 loopback 静态服务器（`pet-runtime.ts:330`），白名单含 `pet/pet.html`、`bubble.html`、`voice-client.js`、`bubble-markdown.js`、两个 skin 资源（`pet-runtime.ts:317-328`），并只服务带 nonce 的路径。

然后建 `BrowserWindow`（`pet-runtime.ts:425`；macOS `type:'panel'`、透明、`alwaysOnTop`、`preload: pet/pet-preload.cjs`、独立 `persist:dsh-bot-pet` session），并 `loadURL('http://127.0.0.1:<port>/<nonce>/index.html')`（`pet-runtime.ts:712`）。

Pet↔Main 走 Electron IPC：频道清单在 `pet-runtime.ts:216-221`，`ipcMain.handle('pet:*')` 集中在 `pet-runtime.ts:591-704`，sender 校验 `assertOwner`/`assertBubble`（`pet-runtime.ts:587-589`）。

Bubble 是第二个独立 `BrowserWindow`，由 `product/pet/src/bubble-window.mjs:124 createBubbleWindowController` 创建，页 `bubble.html`、preload `bubble-preload.cjs`（`pet-runtime.ts:477-483`）；显隐只由主进程 presentation 调 `show/hide`（`bubble-window.mjs:300-319`），气泡自身不持有业务裁决。

音频链路：渲染层 `voice-client.js` 用 `PipecatClient` + `SmallWebRTCTransport`，offer 经 main 代理 `/<nonce>/api/offer → 127.0.0.1:8765/api/offer`（`pet-runtime.ts:342-366`，offerUrl 生成于 `:397`）并带 `x-spike-token`。

### 1.7 Pipecat VoiceWorker

进程由 `ProductPet.configure`（`pet-runtime.ts:1116-1185`）组装 env 后经 `createVoiceWorkerRuntime`（`product/pet/src/voice-worker-runtime.mjs:28`）→ `VoiceWorkerSupervisor.start`（`product/pet/src/voice-worker-supervisor.mjs:155-186`）实际 `spawn`（`voice-worker-supervisor.mjs:159-163`）。

不变量：`NISSE_PIPECAT_WORKER_COMMAND` 指向打包的 `<resources>/voice-worker/VoiceWorker`（dev 为 `.mvv-build/voice-venv/bin/python run_worker.py`），`NISSE_VOICE_WORKER_PORT=8765`，`NISSE_PIPECAT_BRIDGE_DESCRIPTOR=<home>/dsh-home/bot/bridge.json`，provider key 与模型/音色来自 Bot 配置（`pet-runtime.ts:1143-1170`）。

启动前有双前置校验：bridge 健康（读 bridge.json + `/health`，`voice-worker-runtime.mjs:56-84`）与配置完整性（token/command/cwd/descriptor/apiKey，`voice-worker-runtime.mjs:42-54`）；异常退出最多重启 3 次（`voice-worker-supervisor.mjs:129-153`）。

停止：`supervisor.stop` SIGTERM→5s→SIGKILL（`voice-worker-supervisor.mjs:188-212`）；日志经 `createRedactingSink` 做跨块密钥脱敏（`voice-worker-supervisor.mjs:29-66`）。

Worker 只通过 v2 协议连 Host：`HostClientV2`（`product/voice-worker-src/host_client_v2.py:141`）做 `GET /v2/snapshot` 握手（`:240`）、`POST /v2/command`（`:258`）、`GET /v2/stream` SSE（`:312`）；业务事实在 `VoiceMediaBridge.process_frame`（`dsh_bridge.py:650`）产出，模块头明确声明不调用审批/问答/队列/任务 HTTP（`dsh_bridge.py:14-20`）。

### 1.8 Hindsight Memory Runtime

`MemoryRuntime`（`apps/desktop/src/memory-runtime.ts`）拥有两个子进程：`/bin/bash <payload>/scripts/run-server.sh`（`memory-runtime.ts:158-160`；脚本末尾 `exec "$PAYLOAD/runtime/hindsight/HindsightAPI"`，`product/memory/scripts/run-server.sh:30`）与 Node sidecar（`process.execPath` + `ELECTRON_RUN_AS_NODE=1` 跑 `memory/sidecar.mjs`，`memory-runtime.ts:182-185`）。

sidecar 启动后写 `<dataRoot>/sidecar.json`，Main 校验 `pid/token/bank/port` 后再发布 `<dataRoot>/runtime.json`（`memory-runtime.ts:190-199,252-255`）；`dataRoot` 固定 `<DSH_HOME>/memory`（`:76`），两文件均 0600。

两进程用 `detached: process.platform !== 'win32'` 创建（`:131`），停止走 `stopProductProcess` 的进程组 SIGTERM→3s→SIGKILL（`:39-52`）。

Host Integration 启动时读 `runtime.json`（`index.js:175-177`），Electron 在 Host ready 后再 `POST /config` 推送一次（`main.ts:1549-1562`）；即 memory 是可后挂的服务，不阻塞首个 turn。

### 1.9 Bot 设置服务

`startBotConfigServer`（`apps/desktop/src/bot-config-server.ts:139`）监听 `127.0.0.1:59100`（端口常量 `bot-config-server.ts:49`，硬编码），自己生成 token 并做 Host/Origin/`sec-fetch-site` 与 timingSafeEqual 鉴权（`:180-195`）。

页面 `/bot/settings` 由 `bot-settings-page.ts` 生成并在 `<head>` 注入 fetch token 包装（`bot-config-server.ts:196-201`），被 DSH 设置页的 Bot 区块以 iframe 嵌入（`packages/client/ui-brand-official/src/client/BotSettings.tsx:3-24`，URL 经 `window.dshDesktop.botSettingsUrl()` → `main.ts:651` → `preload-app.ts`）。

接口面：`/bot/config` GET/PUT（`:354-362`）、`/bot/status`、`/bot/restart`、`/bot/approval`、`/bot/toggle-main`、`/bot/workspace/pick`、`/bot/prompt/preview`、`/bot/memory/{status,search,export,forget,list,correct,delete,history}`、`/bot/test/{llm,voice}`（`:204-380`）。

它不是 DSH API 的替代：只提供 DSH 设置 UI 需要的嵌入页面与 Bot 专用配置/记忆管理，业务状态仍在 Host 与 DSH。

### 1.10 固定端口与随机端口

| 服务 | 监听 | 端口来源 | 证据 |
|---|---|---|---|
| DSH web server | 127.0.0.1 | `--port 0`（随机） | `apps/desktop-host/src/index.ts:25-30` |
| Host Integration bridge | 127.0.0.1 | `listen(0)`（随机），写入 bridge.json | `nisse/packages/host-integration/lib/index.js:1906-1926` |
| Bot 设置服务 | 127.0.0.1 | **硬编码 59100** | `apps/desktop/src/bot-config-server.ts:49,389` |
| Pet 静态/offer 代理 | 127.0.0.1 | `listen(0)`（随机） | `apps/desktop/src/pet-runtime.ts:387` |
| VoiceWorker HTTP/WebRTC | 127.0.0.1 | **硬编码 8765** | `pet-runtime.ts:1148-1149`、`server.py:586` |
| Hindsight API | 127.0.0.1 | `freePort()`（随机） | `memory-runtime.ts:28-37,153` |
| Memory sidecar | 127.0.0.1 | 随机，写 sidecar.json | `memory-runtime.ts:190-196` |

硬编码 59100 有现实后果：回滚演练里必须先退出在跑实例，否则新进程 `EADDRINUSE`（`product/CURRENT-STATUS.md:203` 已登记）；8765 同理限制多实例共存。

### 1.11 退出路径（谁停谁，按时间顺序）

1. 触发：菜单/托盘/`app.quit()` → `before-quit`（`main.ts:1480`）先 `preventDefault()`，非 skip 场景走 `quitConfirmation.confirm()`；Host 的 `inspectQuit` 经 IPC 询问在跑任务（`host-process.ts:254-258`，调用点 `main.ts:1215`）。
2. `finishQuit`（`main.ts:1460-1478`）：置 quitting/shuttingDown、写 update journal、dispose quitConfirmation/backgroundNotice/tray/updateSchedule/updateDialog/mandatoryUI、隐藏 welcome 与主窗口。
3. 并发四停（`main.ts:1473-1477`）：`backend.close()`、`memoryRuntime.stop()`、`botConfigServer.close()`、`pet.stop()`；任一失败只 `console.error`，最终一律 `app.quit()`。
4. Host 侧：`shutdown` 消息 → `application.shutdown.shutdown(0)` → Host Integration 的 dispose effect 关 SSE/server、删 bridge.json、dispose conversation/registry（`index.js:1946-1961`）。
5. Memory 侧：`memory-runtime.ts:232-239` abort → await boot → `cleanup()`（`:202-208`）清 monitor、停两个进程组、删 sidecar.json/runtime.json。
6. Pet 侧：`pet.stop()`（`pet-runtime.ts:1187-1210`）依次 experience/wake/requests/poll/pause/attention/presentation/bubble、worker.stop、IPC handler 移除、window.destroy、关 pet HTTP server。
7. `app.quit()` 后 `will-quit` 再停一次 memoryRuntime 与 botConfigServer（`main.ts:483`），并释放登录 shell 探测、快捷键、更新调度（`main.ts:520,897,1136`）。

## 2. 模块清单

| Module | Responsibility | Owner of authoritative state | Consumers | Dependencies | Side effects | Lifecycle | Tests | Decision |
|---|---|---|---|---|---|---|---|---|
| DSH Runtime（`packages/**`、`apps/cli`、`apps/web`，0.2.1-rc.3） | 唯一 Agent Loop / Session / 工具执行 / 沙箱 / 官方审批与问答 / Web 服务 | Session 日志与 `packages/core`（产品不复制） | Host Integration（进程内服务）、`apps/desktop-host`、Electron 主窗口 | node、Electron、上游各包 | 文件/命令/网络（经 sandbox）、DSH web server | `runProfile` 启动；由 `application.shutdown` 释放 | 上游测试 + `apps/desktop/tests` 174 个 spec 的多数 | KEEP（例外见 V1） |
| Host Integration（`nisse/packages/host-integration`，`lib/` 15 文件，约 100 KB） | 语音/桌面输入接入、utterance 装配、输入准入与队列、审批/问题投影、`snapshot@1`、命令幂等、产品 bridge | `ConversationService`（`conversation-service.mjs:116`）+ `interaction-registry.mjs` + `createSnapshotStore`（`snapshot.mjs:35`）+ `persistence.mjs` 的 state/receipt 文件 | Pet（HTTP 轮询）、VoiceWorker（SSE+HTTP）、Electron main（health/config/approval/persona）、DSH 主窗口 client plugin | 仅 node 内建 + `ctx` 注入服务；`package.json` 无运行时依赖 | 开 loopback HTTP、写 bridge.json（0600）、state/receipt、audit、`agent.followup`/`agent.cancel`、memory 写入 | cordis `apply` → listen → `ctx.effect` dispose | 15 个 node:test 文件 / 233 例 | REFACTOR（`index.js` 兼 HTTP 路由/DSH 适配/legacy 适配三职） |
| Electron Main（`main.ts` 1595 行 + 约 70 模块） | 单实例、窗口与原生层级、Dock/托盘/菜单/快捷键、更新、登录 shell、`dsh-app://`、创建/关闭四个产品服务 | 壳层状态：窗口、更新、`desktop/settings.json`、子进程句柄 | 全部 renderer 与子进程 | 上游 desktop 包 + 产品 `bot-*`/`pet-*`/`memory-*` + `@deepseek-ai/dsh-home-paths`、`dsh-atomic-write` | spawn 子进程、监听 59100、写 dsh-home、全局快捷键、Dock 显隐、protocol.handle | whenReady → main → before-quit → finishQuit → quit | 31 个 desktop spec 由 `verify-local.sh:30` 固定；共 174 | REFACTOR（Bot 壳层未独立于上游桌面；D7/D16/V3/V4） |
| Pet Runtime（`pet-runtime.ts` 1210 行） | Pet/Bubble 窗口、`/v2` 轮询、声音状态、IPC 面、VoiceWorker 开关、位置与层级 | 窗口/进程句柄 + `kernelSnapshot`（`:216`）+ `voice`（`:189`）；presentation 另有副本（D2/D3） | pet/bubble 渲染层、presentation、VoiceWorker、Host bridge | Electron、`product/pet/src`（动态 import `:477-582`）、bridge HTTP | HTTP server、两个 BrowserWindow、spawn Python、17 个 IPC 频道、写 `pet/logs/desktop.log` | `start` → `configure`（串行 queue）→ `stop`（`:1187-1210`） | `pet-runtime.spec.ts`、`s2-pet-cancel-target.spec.ts`、`round2-unknown-ux.spec.ts` | REFACTOR（拆 Transport、PresentationHost、WorkerSupervisor 三层） |
| Pet UI Presentation（`product/pet/src` 31 个模块文件；`companion-presentation.mjs` 1944 行） | snapshot→显示投影、审批/问题/队列/输入草案渲染、notice、动画、onboarding、偏好 | UI 局部状态（未提交文本、当前问题、notice、偏好 store）；业务状态只读 Host | Pet Runtime（运行在 Electron main 进程内） | node:fs（偏好/皮肤）、无 electron import（注入） | 写 `pet/experience.json`、皮肤目录、经 `settingsRequest` 调 config server | `createCompanionPresentation` → `applySnapshot/applyEvent`；experience/pause/attention 由 ProductPet 驱动 | `product/pet/tests` 17 文件 | KEEP 边界，REFACTOR D1、D8/D10 |
| Pet 渲染层资源（`apps/desktop/resources/pet`：`pet.html`、`bubble.html`、`bubble.css`、`bubble.js`、两个 preload） | DOM、指针/键盘交互、音量条、任务卡、气泡卡片与输入行 | DOM 与本地 focus/scroll | 两个 BrowserWindow | `window.petBridge` 等 preload IPC | 无磁盘写入 | loadURL → destroy | `smoke-pet-ui.mjs`、`bubble-window-controller.test.mjs` | MERGE（bubble 渲染源并入 `product/pet/src`，见 D12） |
| Pipecat VoiceWorker（`product/voice-worker-src`） | WebRTC 媒体、ASR/TTS、VAD/打断、采集生命周期、回声与丢弃保护、Host 命令执行 | 媒体/采集/播放状态在 worker 内；业务路由不拥有（`dsh_bridge.py:14-20`） | pet 渲染层（WebRTC）、Host Integration（facts/ack/SSE） | Pipecat、DashScope WS、aiohttp、HostClientV2 | 麦克风/扬声器、DashScope WebSocket、到 Host 的 HTTP+SSE | supervisor spawn → health → SIGTERM/SIGKILL；异常退出最多重启 3 次 | 9 个 `test_*.py`（U8） | KEEP |
| Memory Runtime（`memory-runtime.ts` 256 行 + `product/memory`） | Hindsight 与 adapter sidecar 的启动/健康/重启/停止；memory HTTP 代理 | `MemoryRuntime` 的 phase/descriptor；数据在 `<DSH_HOME>/memory` | Electron main（设置页 memory 管理）、Host Integration（`/memory/*`） | bash + HindsightAPI、Node sidecar、pg0 | 2 个进程组（Hindsight 内再起 Postgres）、free port、写 sidecar.json/runtime.json（0600） | start/stop/restart；进程组 SIGTERM→3s→SIGKILL | 无单元测试；`f1-m2-memory-e2e.spec.ts` 默认 skip；`memory-acceptance.mjs` | REFACTOR（D7；U11；缺单测） |
| 协议层（v2 + legacy，跨 TS/Python；HTTP/SSE/WebRTC 信令/NDJSON） | `snapshot@1`/事件 seq/命令回执/SSE；legacy REST 与 NDJSON 适配 | Host（`contracts.mjs` 校验与幂等；`snapshot.mjs` seq/epoch） | pet-runtime（v2 主、legacy 回退）、VoiceWorker（仅 v2）、main（bridge 子集）、`product/tools` | 无外部依赖 | 无 | 随 Host 进程 | `kernel.test.mjs`、`s2-cancel-*`、`interaction-registry.test.mjs`、Python `test_voice_*` | REFACTOR（D8/D9/D10） |
| Settings（`bot-config-server.ts` 398 + `bot-settings-model.ts` 742 + `bot-settings-page.ts` 683 + `secret-store.ts` + `experience-store.mjs`） | Bot 配置读写、密钥入 DSH credentials、provider 目录与探测、设置页面、memory 管理、Pet 偏好 | `bot/config.json`（0600）+ DSH `.credentials.yaml`（0600）；Pet 偏好 `pet/experience.json` | 设置 iframe、onboarding、Host（读 config.json）、VoiceWorker（env） | node 内建、`DshCredentialStore`、`bot-providers.ts` | 写两个配置文档、provider 探测、组件重启 | server start → close（`:394-397`）；保存按 `configUpdates` 串行 | `bot-settings-secrets.spec.ts`、`live-config.spec.ts`、`round3-s1-closure.spec.ts`、`mvp-closure.spec.ts` | REFACTOR（D4/D5/D15） |
| Build/Packaging（`product/tools` 34 个 `.mjs`/`.sh` 脚本、`electron-builder-config.mjs`、`build-pet-client.mjs`、两个 PyInstaller spec、`product/versions.json`） | 构建、签名、DMG、资源编排、版本/哈希登记 | `product/versions.json` + 仓外 `macos-build.json`/`gate-map.json` | 发布流程、验收脚本 | pnpm/uv/PyInstaller/electron-builder | 写 `.mvv-build`、DMG、app、签名 | 一次性；`build-macos.sh` 第 39 行先跑 `verify-upstream` | `product/tools/tests` 7 个测试文件 | REFACTOR（D11；V2 阻断） |
| Gates（`verify-local.sh`、`verify-upstream.mjs`、`verify-product-docs.mjs`、`dev-doctor.mjs`、`gate-map.mjs`、`stability-beta2.mjs`、`accept-*`） | 仓库完整性、文档、构建资源、原生验收、稳定性回放 | `gate-map.json`、`RESULTS.json`、证据文件 | Lead/发布决策 | node、pnpm、macOS | 只读检查 | 一次性 | `product/tools/tests`（gate-map/dev-doctor/artifacts 等） | REFACTOR（V2；入口硬编码 31 个 desktop spec） |
| Tests | 行为回归 | 各模块 | CI/本地 | node:test、vitest、unittest | 无 | 一次性 | host-integration 15 / pet 17 / tools 7 / python 9 / desktop 174 spec | KEEP |
| Scripts/Tools（一次性验收与诊断脚本） | 冒烟、验收、诊断、清理 | 脚本自身 | 验收流程 | node/pnpm/python | 起真实 Host、真实媒体、写证据 | 一次性 | 部分被 `product/tools/tests` 覆盖 | KEEP，但 legacy 端点主要消费者在这里（D8/U7） |
| Documentation（`docs/` 顶层 45 篇 + `docs/roadmap/` + `product/CURRENT-STATUS.md` + `review/`） | 唯一当前事实 + 已批准路线图 + 历史证据 | `product/CURRENT-STATUS.md`（§0 声明唯一入口） | 人、Lead、验收 | Markdown 门禁脚本 | 无 | 无 | `verify-product-docs.mjs`（既有红项见 CURRENT-STATUS §4.2） | KEEP（历史证据不得改写） |
| 上游客户端扩展（`packages/client/ui-brand-official/src/client/BotSettings.tsx` + `index.ts`） | 在 DSH 设置页嵌入 Bot 设置 iframe | 无（纯视图） | DSH 主窗口 | 上游 client 框架、`window.dshDesktop` | 加载 loopback iframe | 随页面 | 无直接测试 | MERGE（迁回 host-integration client plugin，见 V1） |
| `apps/desktop-host`（405 行） | Electron 与 DSH runtime 之间的薄壳：profile 装载、IPC 控制、office 引擎 | DSH runtime 自身 | Electron main | 上游 `dsh-app-boot`、`profile-boot`、`host-webserver` 等 | 起 web server、发 ready/fatal/platform-session | `runProfile` → `shutdown` | `host-process.spec.ts`、`main-startup.spec.ts` | KEEP |
| Wake word（`product/pet/src/wake-word` 5 文件 + `wake-model` + `sherpa-onnx-node`） | 离线唤醒检测与关键词 | experience store 的 `wakeWordEnabled/wakeWordPhrase` | `pet-runtime.configureWake`（`:1095-1114`） | sherpa-onnx-node（native）、worker 线程 | 麦克风常听、模型缓存 | configureWake 启停 | `smoke-wake-word.mjs` | KEEP（配置三写见 D4） |
| Memory adapter（`product/memory/adapter/m1-c-hindsight`） | Hindsight 客户端封装、写入锁、敏感字段处理 | Hindsight 数据库 | sidecar.mjs、Host memory 代理 | vendored `hindsight-client` | 写 Hindsight | 随 sidecar 进程 | 仅 `memory-acceptance.mjs` 端到端 | KEEP |

表外说明：上表 Owner 列是模块级归属；跨模块的状态归属与次要副本位置见 §2.1 与 §5，权限/审批矩阵属 `ownership-matrix.md` 的范围，本文不展开。

### 2.1 关键状态的权威归属与副本

| 状态 | 唯一权威 | 现存次要副本 |
|---|---|---|
| utterance / 输入队列 / 确认草案 | Host `ConversationService`（queue/draft/utterance 三个 model，`conversation-service.mjs:30` import、`:116` 组合） | Pet presentation 的 `legacy.queue`（遗留模式） |
| pending 审批与问题 | Host `interaction-registry.mjs` + 官方 DSH 生命周期 | presentation 的 `projection.interactions`（只读投影） |
| turn 执行状态 | Host `createTurnModel` + DSH session 事件 | `pet-runtime.ts:216` 的 `kernelSnapshot.execution`；presentation 的 `projection.execution` |
| 采集/播放状态 | Host conversation（`playback`、`capture` 对象） | Python `session_state` 与 `_media_state()`（`dsh_bridge.py:573`）；渲染层 DOM |
| snapshot 序号/hostEpoch | Host `snapshot.mjs` 的 `seq`/`hostEpoch` | `pet-runtime.ts` 的 `kernel.{lastSeq,hostEpoch,snapshotSeq}`；presentation 的 `lastEventSeq`/`knownEpochs` |
| Bot 配置（provider/persona/approval/workspace） | Electron `bot/config.json`（`bot-settings-model.ts:275-308`） | Host 每次使用前重读（`index.js:183-232`） |
| 密钥 | DSH credentials 文件（0600，非 Keychain） | 启动时注入的子进程 env（`WHALEGIRL_LLM_API_KEY`、`DASHSCOPE_API_KEY`） |
| Pet 偏好 | `pet/experience.json`（`experience-store.mjs`） | 渲染层内存副本（`voice-client.mjs:16` 的 `preferences`） |
| bridge 描述符 | Host Integration 写入的 `bot/bridge.json` | 6 处独立解析（V6） |
| memory 描述符 | `MemoryRuntime` 发布的 `memory/runtime.json`/`sidecar.json` | Host 的内存副本 `publishedMemory`（`index.js:175`） |
| 声音相位 | 无单一 owner（D3） | worker `/health`、`ProductPet.voice`、presentation `voiceState`、渲染层 DOM |
| 气泡可见性 | 无单一 owner（D1） | presentation `visible/lastPayloadKey`、bubble controller `visible/lastPayload` |

## 3. 依赖方向

### 3.1 允许方向（从源码归纳）

产品 → 运行时单向：`apps/desktop/src`、`product/**`、`nisse/packages/host-integration` 可依赖 `packages/**`/`@deepseek-ai/*`；反向改动只允许 `product/upstream-allowlist.json` 显式登记的 47 个文件（`product/tools/verify-upstream.mjs:7`）。

Host Integration 只能通过 `ctx` 注入使用 DSH：`inject = ['agents','permissionPresets','approval']`（`index.js:24`），其余用 `ctx.get?.()`（如 `index.js:397-421` 的 `sessionPersistence`、`userQuestions`、`sessionProjections`、`workspaceRegistry`）；它不 import 任何 DSH 包、Electron 或 `product/**`（其 import 仅为 node 内建与本目录 `./*.mjs`，见各文件头部）。

Python Worker 只走 v2：测试显式断言不得出现 `/approval`、`/questions/answer`、`/interactions`、`/task-state`、`/voice/turn`、`/cancel`（`product/voice-worker-src/test_voice_controls.py:31-40`、`test_media_playback_boundary.py:288-289`）。

Presentation 只读：`product/pet/src/companion-presentation.mjs:1-19` 声明它只读 snapshot/事件、UI 局部状态限于未提交文本/当前问题/瞬时诊断/滚动焦点，业务过期只由 snapshot 内容决定。

### 3.2 允许的依赖图

```
packages/** (DSH runtime)  ←──  packages/client/** (上游 UI，被产品改 8 个文件)
      ▲   ▲   ▲                          ▲
      │   │   └── apps/desktop-host ─────┘（经 ctx 注入 DSH 服务）
      │   └────── apps/desktop (Electron) ──► resources/pet（构建自 product/pet/src）
      │                 │
      │                 └──────► nisse/packages/host-integration（插件，运行在 Host 内）
      │                                    │
      │                                    └──► 仅 node + ctx 注入
      └── product/voice-worker-src ⇢ 只经 v2 协议 → Host Integration（不 import 任何 JS）
```

### 3.3 已证实的违规

**V1（严重）产品代码进入上游包树，且完整性门禁看不见。** `packages/client/ui-brand-official/src/client/BotSettings.tsx` 是产品新增组件；`product/upstream-allowlist.json` 共 47 条，`ui-brand-official` 只登记 `Brand.tsx` 与 `index.ts`（第 87-96 行），没有 `BotSettings.tsx`；`verify-upstream.mjs:8` 只遍历上游 manifest 里的文件，新增文件天然不入校验。产品侧已有合法机制可用（`nisse/packages/host-integration/package.json` 的 `dsh.client` + `src/client/index.js`）。

**V2（严重）上游完整性 manifest 在本树缺失，`verify-upstream` 不可运行。** `product/tools/verify-upstream.mjs:6` 无条件读 `product/upstream-integrity.json.gz`，但 `git ls-tree HEAD product/` 只有 7 个条目、无此文件，工作树也没有（全库仅 `review/voice-task-lifecycle-2026-10-27/evidence/upstream-integrity.txt` 留历史输出）。它是 `product/tools/verify-local.sh:17` 与 `product/tools/build-macos.sh:39` 的第一条门禁，因此文档所述统一验证/构建入口在本 HEAD 会立即 ENOENT。

**V3（中）Electron main 依赖 Pet UI 源码。** `apps/desktop/src/memory-runtime.ts:96-106` 在 dev 下动态 import `product/pet/src/dev-memory-resolver.mjs` 解析 memory payload；基础设施层反向依赖表示层。

**V4（中）Electron main 直接操作 DSH 渲染层 DOM。** `apps/desktop/src/main.ts:467-471` 的 `onOpenSettings` 用 `webContents.executeJavaScript` 找文本为「设置」的按钮点击，再找「Bot」点击；契约依赖上游按钮文案与顺序，无类型、无版本协商。

**V5（中）Host 进程读取 Electron 壳层私有文件。** `nisse/packages/host-integration/lib/index.js:183` 定义 `bot/config.json` 并在 `readBotConfig()`（`:186-192`）每次重读；`index.js:175-177` 直接读 `memory/runtime.json`。Host 因此依赖 Electron 写出的两个文件格式，属反向数据依赖且无 schema 版本。

**V6（低）bridge.json 描述符在 6 处独立解析。** `main.ts:380`（`callBridge`）、`:389`（`readyBridge`）、`:473`（`onApproval`）、`pet-runtime.ts:270-274`（`descriptor()`）、`voice-worker-runtime.mjs:56-84`（`checkBridge`）、`host_client_v2.py:160-176`（`load_descriptor`）；契约跨 JS/TS/Python 三语言重复。

**V7（低，边界归属）Presentation 运行在 Electron main 进程内。** `pet-runtime.ts:485-500` 动态 import `pet/companion-presentation.mjs` 并注入 `show/hide/animate/send`；因此「Pet UI」与「Electron Main」只能按模块、不能按进程切分，main 同时持有系统集成与产品投影（D2/D3）。任务书 §2.2 D 的“不得把所有产品业务状态迁移到 Main”必须按模块判。

**V8（低）snapshot 契约二次实现。** Host 侧由 `conversation-service.mjs:1321 snapshotSections()` 与 `snapshot.mjs` 生成；Pet 侧 `companion-presentation.mjs:234-288 normalizeSnapshot()` 自行重新归一化同一 payload，两侧只共享 `.d.mts` 类型声明，无共享运行时校验。

## 4. 关键调用链

### 4.1 (a) 用户说话 → ASR → Host → DSH turn → 审批 → TTS

1. 渲染层 `voice-client.js`（源 `product/pet/src/voice-client.mjs`）建 `PipecatClient`+`SmallWebRTCTransport`，endpoint 取自主进程推送的 `pet:voice-state`（`pet-runtime.ts:263-266` 的 publish，offerUrl 见 `:397`）。
2. 信令：渲染层 `POST /<nonce>/api/offer` → `ProductPet.start` 的 listener 转发到 `127.0.0.1:8765/api/offer` 并附 `x-spike-token`（`pet-runtime.ts:342-366`）→ `server.py:586 offer()` 建 `SmallWebRTCTransport`。
3. ASR 在 `run_dsh_pipeline`（`server.py:302`）中运行，转写帧进入 `VoiceMediaBridge.process_frame`（`dsh_bridge.py:650`），最终转写走 `_report_transcript_fact`（`:707`）→ `_report_facts`（`:500`）→ `HostClientV2.send_command`（`host_client_v2.py:258`）发 `POST /v2/command {type:'voice.facts'}`。
4. Host 入口 `index.js:1498`：`validateCommand`（`contracts.mjs`）→ `receiptStore` 幂等检查（`:1506-1515`）→ `conversation.handleCommand`（`conversation-service.mjs:1123`）。
5. `case 'voice.facts'`（`conversation-service.mjs:1145-1163`）→ `applyCaptureFacts`（`:425`）→ `assembler.tick()` → `routeUtterance`（`:491`）→ `routeSegment`（`:557`）→ `acceptInput`（`:835`）→ `admitDirect`（`:909`）。
6. `admitDirect` 调 `runtime.submitTurn`（`:919`，实现 `index.js:397`）→ `index.js:1318 submitTurn`：`ensureConversationForTurn`（必要时 `ctx.agents.create`，`index.js:1226`）→ `recallForTurn` → `agent.followup(message)`（`index.js:1351`）；turn 自此归 DSH。
7. 审批：DSH `approval/request` → `approvalAnswerer`（`index.js:854-896`，`prepend:true` 注册于 `:901`）→ `decideProductApproval`（`approval-decision.mjs`）按 read-probe/精确 grant/never-ask/ask-once 决策，否则 `interactions.ask('approval', ...)` 进 `interaction-registry.mjs` → `emit('interactions.changed')` 进 snapshot。
8. 回答：`pet-runtime.pollKernelV2`（`:790-808`）拉 `/v2/events` → `presentation.applyEvent` → 渲染 bubble；用户点击 → `ipcMain.handle('pet:approval')`（`:636-650`）→ `dispatchPresentationCall` → `sendKernelCommand('interaction.resolve')`（`:899-928`）→ `POST /v2/command` → `conversation.handleCommand` 的 `interaction.resolve`（`:1165-1190`）→ `registry.resolve` → 官方审批生命周期结束，工具继续或拒绝。
9. TTS：`ctx.on('agent/assistant-stream')`（`index.js:773-818`）把 text-delta 给 `conversation.onAssistantDelta`（`conversation-service.mjs:1038`）→ `emitCommand('speech.append')`（`:1048`）→ `runtime.emitCommand` 记为 `stream.record('command')`（`index.js:408-412`）→ Worker 的 SSE（`index.js:1476` `/v2/stream`）收到 command → `dsh_bridge._execute_command`（`:283`）→ `_cmd_speech_append`（`:397`）→ Pipecat TTS；`onAssistantEnded`（`:1053`）发 `speech.end`。

### 4.2 (b) 设置保存 → 按组件生效

1. 页面：DSH 设置 Bot 区块 iframe 加载 `http://127.0.0.1:59100/bot/settings?token=…`（`main.ts:651` 提供 URL；`bot-config-server.ts:196-201` 注入 fetch token 包装）。
2. 保存请求：`PUT /bot/config`（`bot-config-server.ts:354-362`）→ `readConfig` → `assertCredentialDestination`（`:39-47`，禁止换 destination 不换 key）→ `mergeBotConfigEdit` → `writeBotConfigFile`（`bot-settings-model.ts:291-308`，密钥写 DSH credentials）→ `hooks.onConfigSaved(config, stored)`。
3. Electron：`main.ts:433-452` 把更新排进串行链 `configUpdates`（`:450-452`）；`update()` 内只在 `memory.enabled` 变化时 `memoryRuntime.restart`（`:435-436`），`readyBridge()` 等 bridge+`/health`（`:389-397`，60s），`POST <bridge>/config` 只带变更的 `llm`/`memory`（`:438-443`），`pet.updateBehavior`（`:445`），仅当 voice 或「模型 key 是否存在」变化才 `pet.configure`（`:447-448`）重启 VoiceWorker（`pet-runtime.ts:1116-1185`）。
4. Host：`/config`（`index.js:1656-1682`）更新 llm 与 memory 端点；persona/approval/workspace/behavior 不需推送，因为 Host 每次使用前重读 config.json（`index.js:183-232`）。
5. 生效边界：memory 换库只重启 memory 两进程；语音参数只重启 worker；人格/审批/工作区在下一 turn 生效；桌宠与主窗口不重建（对应 V001-03）。不一致见 D15：先落盘再触发副作用。
6. 失败：`bot-config-server.ts:391-396` 统一回 500；`configUpdates` 的 rejection 被 `.catch` 吞掉以续接下一次（`main.ts:451`），所以单次失败不阻塞后续保存。

### 4.3 (c) App 退出 → Worker / Memory 清理

1. `before-quit`（`main.ts:1480-1500`）`preventDefault()` → 非 skip 场景 `quitConfirmation.confirm()`；Host 的 `inspectQuit` 经 IPC（`host-process.ts:254-258`，调用 `main.ts:1215`）。
2. `finishQuit`（`main.ts:1460-1478`）：置退出标志、写 update journal、dispose 各 UI 组件、隐藏窗口。
3. 并发四停（`:1473-1477`）：`backend.close()`、`memoryRuntime.stop()`、`botConfigServer.close()`、`pet.stop()`。
4. Host：`{type:'shutdown'}` → `application.shutdown.shutdown(0)`（`desktop-host/src/index.ts:52-58`）→ Host Integration `ctx.effect` 清理（`index.js:1946-1961`）→ `shutdown-complete` → disconnect；超时按 10s/SIGTERM/SIGKILL 升级（`host-process.ts:288-308`）。
5. Memory：abort → await boot → cleanup 清 monitor、`stopProductProcess(sidecar)`、`stopProductProcess(server)`、删 sidecar.json/runtime.json（`memory-runtime.ts:202-208,232-239`）。
6. Pet/Worker：`pet.stop()` 停 experience/wake/requests/poll/pause/attention/presentation/bubble → `worker.stop()`（`voice-worker-runtime.mjs:160-176` → SIGTERM 5s → SIGKILL）→ 移除 IPC → `window.destroy` → 关 pet HTTP server（`pet-runtime.ts:1187-1210`）。
7. `will-quit` 再停 memoryRuntime 与 botConfigServer（`main.ts:483`），并释放登录 shell 探测、快捷键、更新调度（`main.ts:520,897,1136`）。

## 5. 重复状态与竞争控制器

**D1（中）气泡可见性两层各自持有。** `companion-presentation.mjs:484-492`（`publish`：`visible`/`lastPayloadKey`/`display`）与 `:495-502`（`hideSurface`）在一侧，`bubble-window.mjs:135-136`（`visible`/`lastPayload`）、`:300-311`（`show`）、`:313-319`（`hide`）在另一侧；渲染进程崩溃时 `bubble-window.mjs:246-247` 只重置 controller 的 `visible/ready`，presentation 仍 `visible=true` 且同 key 内容不重发（`:485-488`），气泡重建后不会自愈。

**D2（中）主进程内两份 snapshot。** `pet-runtime.ts:216` 的 `kernelSnapshot`（供 `captureCancelTarget` `:994-1008`、`inspectTask` `:274`、`positionBubble` `:1082-1094`）与 presentation 的 `projection`（`companion-presentation.mjs:307-308`）同源（`pet-runtime.ts:763-780,790-808`），但 `applySnapshot` 返回 `applied:false`（stale seq，`companion-presentation.mjs:937-946`）时会分叉。

**D3（中）声音相位多副本。** `ProductPet.voice`（`pet-runtime.ts:189`，`publish` `:263-266` 推渲染层）、presentation `voiceState`（`companion-presentation.mjs:344`，驱动动画）、worker `/health`（`server.py:459-482`）、渲染层 DOM `#voice-state` 各一份，没有单一状态机。

**D4（中）唤醒词三处写、一处从不读。** Bot 配置 `voice.wakeWord`（`bot-settings-model.ts:80,98,173`；页面字段 `bot-settings-page.ts:113`；onboarding 写 `onboarding.mjs:267,330`）、Pet 偏好 `wakeWordEnabled/wakeWordPhrase`（`experience-runtime.mjs:14,73-74,83`）、VoiceWorker env `DSH_WAKE_PHRASE` 被固定写空串（`pet-runtime.ts:1158`，全库仅此一处出现）。实际生效的是 experience store；`config.voice.wakeWord` 是死配置。

**D5（中）Provider 目录与默认值四份。** `bot-providers.ts:37-93`（5 个 LLM + 1 个语音供应商）、`onboarding.mjs:46-55`（LLM/VOICE_PROVIDER_CHOICES）、`bot-settings-model.ts:98`（默认 baseUrl/model/`Cherry`）、`pet-voice-route.ts:6-14`（默认 model、legacy 供应商别名与降级提示），另有 `pet-runtime.ts:1161` 硬编码 `DASHSCOPE_TTS_MODEL` 与 `product/versions.json` 的 voice 段。

**D6（中）版本号多来源。** 权威声明为 `product/versions.json` + `apps/desktop/package.json`（`CURRENT-STATUS.md:38`），但 `host-integration/lib/index.js:390-391`、`:1449` 与 `conversation-service.mjs:1328-1329` 各写死 `'0.0.1-beta2'`/`'0.2.1-rc.3'` 回退；`NISSE_PRODUCT_VERSION`/`NISSE_RUNTIME_VERSION` 只被读取，全库无写入点。

**D7（中）同一资源的停止点重复。** `memoryRuntime.stop()` 与 `botConfigServer?.close()` 同时出现在 `will-quit`（`main.ts:483`）与 `finishQuit`（`:1474`）；前者靠 `stopping` 幂等（`memory-runtime.ts:234-238`），后者无幂等保护（`bot-config-server.ts:394-397`）。

**D8（高）两代协议共存于同一 Host。** v2：`/v2/snapshot`、`/v2/events`、`/v2/stream`、`/v2/receipt`、`/v2/command`（`index.js:1465-1529`）。legacy：`/turn`（`:1869`）、`/voice/turn`（`:1819`，NDJSON 流，驱动 W2 帧 `bridgeFramesFor` `:610-658` 与 `/events` `:1874`）、`/approval`（`:1693`）、`/interactions`（`:1725`）、`/questions/answer`（`:1729`）、`/task-state`（`:1534`）、`/cancel`（`:1766`）、`/sessions/create`（`:1622`）、`/conversation/new`（`:1617`）、`/history`（`:1549`）。legacy 仍有产品消费者：`pet-runtime` legacy 模式（`:719-737,847-874`）、`main.ts:473` 的 `/approval`、`product/tools/smoke-host.mjs`、`accept-native-beta2.mjs:415`，因此不能直接删，必须迁移后成组退役。

**D9（中）取消任务两条实现、四个触发者。** v2 `stopTask` 用捕获目标发 `control.cancel-task`（`pet-runtime.ts:1029-1051` + `captureCancelTarget` `:994-1008`）；legacy 现读 `/task-state` 再 `/cancel`（`:1053-1080`）；触发者是控制词（Host `executeControl` `conversation-service.mjs:574-644`）、气泡按钮、idle 监视（`pet-runtime.ts:573-581`）、`pet:cancel` handler（`:651-654`）。裁决点唯一（Host cancel-router），但线上格式与目标获取方式两套。

**D10（中）审批/问答提交在三层各有实现。** presentation 仍拼 legacy REST 路径（`companion-presentation.mjs:1312` `/questions/answer`、`:1505,1515` `/approval`），`pet-runtime.dispatchLegacyCall` 再翻译成 REST（`:933-967`），v2 走 `sendKernelCommand`（`:899-928`）；同一业务动作经历「path → 映射 → 线上协议」三段。

**D11（中）资源/版本清单四处维护。** `electron-builder-config.mjs:160-161,177-194`（files/extraResources）、`product/tools/check-built-resources.mjs:10-11`、`product/tools/build-macos.sh:49-61`（staging）、`product/tools/dev-doctor.mjs` 的资源检查，以及 `product/versions.json` 的 pet/voice/memory/wakeWord 段；新增一个资源需同步 4-5 处。

**D12（低）渲染层源平面分裂。** `product/pet/src` 是主/pet 渲染源，由 `apps/desktop/scripts/build-pet-client.mjs:9-55` 打包并复制到 `resources/pet`；但 `bubble.html`/`bubble.css`/`bubble.js` 与两个 preload 只存在于 `apps/desktop/resources/pet`（tracked，无 `product/pet/src` 源），因此「Pet UI」有两个源根目录。

**D13（低）通知与气泡是两条独立通道。** 系统通知由 `desktop-attention.mjs` 经 Electron `Notification` 发（`pet-runtime.ts:536-547`），气泡 notice 由 `postNotice`（`companion-presentation.mjs:514-528`）发；去重只在各自域内（`dismissedNoticeIds`、`lastShownNoticeId`），跨通道无统一投递状态。

**D14（低）旧配置兼容解析四套。** `legacy-preferences.mjs:6-11`（`QWEN_AUDIO_*` 环境变量迁移）、`pet-voice-route.ts:6-14`（旧语音供应商/模型保留）、`bot-runtime.ts:181-200`（旧全权托管块检测，迁移写 `:320-336`）、`bot-settings-model.ts` 的 `migratePlaintextSecrets`（明文密钥迁移）；缺统一迁移入口与统一报告。

**D15（中）设置保存跨越「写盘」与「生效」两步，非原子。** `bot-config-server.ts:355-361` 先 `writeConfig(merged)` 再 `await hooks.onConfigSaved(...)`；后者失败走到 `:391-396` 回 500，但文件已落盘，页面显示失败而配置实际已变。

**D16（中）退出清理并发且无依赖顺序。** `main.ts:1473-1477` 用 `Promise.all` 同时 `backend.close()`（杀 Host）与 `pet.stop()`（停 VoiceWorker）；Worker 持有指向 Host 的 `/v2/stream`，Host 先死时 Worker 停止过程会看到断流，且 `voice-worker-runtime.mjs:101-110 waitForBridge` 存在重试路径；没有「先停 Worker 再停 Host」或反向的显式编排。

## 6. 未验证项（UNVERIFIED）

**U1** 本 HEAD 上 `verify-upstream` 是否被某流程跳过或重新生成 manifest：仓内无 `product/upstream-integrity.json.gz` 的生成器（grep 只有 `verify-upstream.mjs:6` 一处引用），历史 PASS 只留在 `review/voice-task-lifecycle-2026-10-27/evidence/upstream-integrity.txt`。settle：运行该脚本看 ENOENT，或由 Lead 确认该文件的生成/存放策略。

**U2** `product/pet/src/assets/icons/*.svg`（6 个中文名图标）是否仍有消费者：grep `assets/icons` 与文件名引用均无命中，但它们未被 `build-pet-client.mjs:48` 复制。settle：打包产物与设计/皮肤包确认后再判 REMOVE。

**U3** `BotRuntimeConfig.voice.wakeWord` 是否在仓外被消费：仓内只有写入与回显。settle：在真实启动中改唤醒词，观察 Pet/VoiceWorker 行为是否变化。

**U4** legacy REST 端点是否仍被生产路径调用：`/voice/turn`、`/events`、`/turn`、`/sessions/create` 在 `pet-runtime` 与 Python 中均无调用，只有 `product/tools/*` 冒烟脚本调用。settle：打包 App 内对这些 path 打点统计。

**U5** Electron main 崩溃时 Python VoiceWorker 是否成孤儿：`voice-worker-supervisor.mjs:159-163` 的 spawn 未用进程组、无父进程死亡处理，POSIX 下父死子留。settle：`kill -9` Electron main 后检查 8765 端口与 `VoiceWorker` PID。

**U6** `NISSE_PRODUCT_VERSION`/`NISSE_RUNTIME_VERSION` 是否由打包或启动脚本注入：grep 只有读取处（`index.js:390-391`），未逐行核对所有环境拼装点。settle：打包 App 内 `env | grep NISSE_` 或 Host ready 前读子进程环境。

**U7** `/events` 的 W2 帧（`index.js:610-658`）是否还有 `product/tools` 之外的消费者（旧 Qwen voice stack 客户端）。settle：同 U4 的运行时打点。

**U8** `product/voice-worker-src` 的 9 个 Python 测试在本机是否可运行：`CURRENT-STATUS.md:109` 记录无 venv、`BLOCKED-ENVIRONMENT`。settle：用 Python 3.12.13 + `requirements-macos.lock` 建 venv 后 `unittest discover`。

**U9** `apps/desktop/tests` 174 个 spec 中哪些属产品改动、是否都被入口覆盖：`verify-local.sh` 固定 31 个 desktop spec，其余多为上游（`macos-*`、`welcome-*`）。settle：与 ownership-matrix 交叉核对，由 Lead 决定是否补入口。

**U10** 打包后 Host 是否确实经 `profiles/desktop/node_modules/nisse-host-integration` 软链加载本仓包：`bot-runtime.ts:280-303` 运行时建链，`electron-builder-config.mjs:190` 把包复制到 `Resources/host-integration`；只读 Resources 下建链的实际权限未证。settle：在已安装 App 内检查软链目标与 `bridge.json` 是否生成。

**U11** Hindsight 的 Postgres 子进程是否随进程组回收：`stopProductProcess` 只对 `MemoryRuntime.launch` 创建的 `detached` 进程发信号（`memory-runtime.ts:131`），pg0 拉起的 postgres 归属未证。settle：退出后检查 `pgrep postgres` 与数据目录锁文件。

## 7. 决策汇总与 Phase 1 优先顺序

KEEP：DSH Runtime（除 V1 的上游客户端扩展）、Host Integration 的会话/审批/snapshot 内核、VoiceWorker、Memory adapter、Host 进程宿主、Wake word、Tests、Documentation（唯一当前事实）。

REFACTOR（按严重度）：① V2 上游完整性 manifest 缺失（阻断 `verify-local`/`build-macos` 入口）；② V1 上游包内产品代码迁回 `host-integration` client plugin；③ D8/D9/D10 legacy 协议成组退役（先迁移 `product/tools` 与 `pet-runtime` legacy 分支）；④ D4/D5/D6/D11 版本、默认值、资源清单收敛到单一来源；⑤ D1/D2/D3 显示、snapshot、声音状态收敛到单一 owner；⑥ D7/D16 退出清理去重与排序；⑦ V3/V4/V5/V6 边界反依赖拆除。

MERGE：`apps/desktop/resources/pet` 的 bubble 渲染源并入 `product/pet/src`；上游 `ui-brand-official` 的 Bot 设置组件并入 `host-integration` client bundle；Settings 的 provider 目录合并为单一 catalog。

REMOVE（须先完成引用与证据检查）：`config.voice.wakeWord` 若确认死配置（D4/U3）；`product/pet/src/assets/icons/*` 若无消费者（U2）；`/voice/turn` + W2 帧若确无消费者（D8/U7）；`DSH_WAKE_PHRASE` 空写（D4）。
