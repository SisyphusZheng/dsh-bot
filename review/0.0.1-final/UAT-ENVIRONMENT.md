# UAT 环境记录（0.0.1 最终候选）

记录时间：2026-11-02（本轮）。所有字段来自本轮命令输出，不是转述。

## 1. 主机

| 项 | 值 | 来源 |
|---|---|---|
| macOS | 26.5.1（Build 25F80） | `sw_vers` |
| 机型 | MacBook Air（Mac14,2），Apple M2 | `sysctl hw.model` / `machdep.cpu.brand_string` |
| 架构 | arm64 | `uname -m` |
| 内存 | 16 GiB | `sysctl hw.memsize` |
| 测试期间磁盘余量 | 约 2.1–4.2 GiB（构建/验收后清理） | `df -k /System/Volumes/Data` |
| Node / pnpm | v24.18.0 / 11.28.5（仓库固定） | `node --version`、`npx pnpm@11.28.5 --version` |

## 2. 音频设备

| 项 | 值 |
|---|---|
| 输入 | MacBook Air 麦克风（内置，唯一输入设备） |
| 输出 | MacBook Air 扬声器（默认输出） |
| 蓝牙耳机 | **未连接**（本轮无该设备，蓝牙路径为 BLOCKED-EXTERNAL） |

因此"外放回声"只在理论路径上覆盖；"蓝牙耳机"必须由用户在实际设备上补测。

## 3. 网络与代理

- `scutil --proxy` 显示存在代理例外列表（`127.0.0.1`、`localhost`、`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`*.local` 等）。
- 本轮真实 Provider 调用**成功**（见 UAT-APPROVAL / UAT-HINDSIGHT），说明当前网络下 provider 直连策略可用。
- 「系统 SOCKS 开启且无 NO_PROXY、未安装 python-socks」这一 V001-02 场景本轮未构造；属 BLOCKED-ENVIRONMENT（需要改系统代理并重启 App）。

## 4. Provider 配置（只记录非敏感字段）

| 项 | 值 |
|---|---|
| LLM Provider | `opencode-go` |
| LLM 模型 | `deepseek-v4.1-flash` |
| 语音 Provider | `dashscope`（`qwen3-asr-flash-realtime` / `qwen3-tts-flash-realtime`） |
| 凭据位置 | `~/Library/Application Support/dsh-bot/dsh-home/.credentials.yaml`（0600），本轮**未读取内容、未复制到任何报告** |
| 审批模式 | `ask-each`（每项询问），`onceMinutes=10` |
| 播放风格 | 取配置默认 |

真实 LLM 调用确实发生：回复内容为模型生成并自述模型名，延迟 3.7–10.9 s。

## 5. 记忆

| 项 | 值 |
|---|---|
| 真实个人 Hindsight 目录 | `~/Library/Application Support/dsh-bot/dsh-home/memory`，104 MiB |
| 备份 | `~/Documents/projects/dsh-bot-backups/uat-real-20261102T210818/dsh-bot`（476 MiB，`ditto` 整目录） |
| 隔离验收库 | 本轮第一段使用隔离 user-data（`.mvv-build/uat-real/user-data`） |
| 真实库验收 | **已授权并执行**：先用备份，再在真实库写入一条标注清楚的事实（见 UAT-HINDSIGHT） |

## 6. 应用与产物

| 项 | 值 |
|---|---|
| DMG | `dsh-bot-0.0.1-884fdb12-mac-arm64-unsigned.dmg` |
| DMG SHA-256 | `127551d1982d70a9640cc921e559b23a873984a16376a2943a4b76c70c0fc015` |
| 安装方式 | 先尝试直接从只读 DMG 挂载卷运行（会挂起，见 UAT-RESULTS D-01），随后复制到 `.mvv-build/uat-real/app/dsh-bot.app` 运行 |
| 隔离 user-data | `.mvv-build/uat-real/user-data`（预置真实 `config.json` 与 `.credentials.yaml` 副本，`autoStart` 强制 `false`） |
| 真实 user-data | `~/Library/Application Support/dsh-bot`（仅在记忆验收阶段使用，`dsh-home/bot/config.json` 临时改为 `autoStart:false` 后按字节还原） |
| 旧安装 | `/Applications/dsh-bot.app`，版本 `0.0.1-beta`，bundle `ai.dshbot.app`，**未覆盖** |
| 登录项 | 验收前：`豆包工作, 阿里云盘, Kimi, 夸克`；验收后相同（未新增 dsh-bot 登录项） |

## 7. 未在本机提供的条件

| 条件 | 状态 |
|---|---|
| 真人发声、真麦克风十轮 | 不可由自动执行者提供 → BLOCKED-EXTERNAL |
| TCC 交互授权（麦克风/辅助功能/屏幕录制） | 需真人点击系统对话框 → BLOCKED-EXTERNAL |
| 蓝牙耳机 | 设备未连接 → BLOCKED-EXTERNAL |
| 多显示器 | 单屏 → BLOCKED-ENVIRONMENT |
| 物理鼠标穿透、Spaces | 需真人物理操作 → BLOCKED-EXTERNAL |


## 8. 最终候选复验的环境补充（42052107）

| 项 | 值 |
|---|---|
| 最终 DMG | `dsh-bot-0.0.1-42052107-mac-arm64-unsigned.dmg`，SHA-256 `a97fb231…`，702,295,947 B |
| app.asar | `8fc4f577…` |
| 构建/最终 HEAD | `42052107ccf78513d904e09be6e61d79b5518abb`（相同） |
| 验收运行位置 | `/tmp/dsh-accept-wt`（同一提交的独立 worktree） |
| 为什么不在仓库目录跑 | 新 ad-hoc 签名触发 macOS "访问文稿文件夹" TCC 提示；user-data 位于 `~/Documents` 下时应用启动被该提示阻塞。移出 Documents 后 3 秒出现 bridge |
| 结论 | 环境/路径问题，不是产品缺陷；日常使用把 user-data 放在 Documents 外，或首次提示点"允许" |
