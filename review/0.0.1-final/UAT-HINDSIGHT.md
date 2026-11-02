# UAT · 真实个人 Hindsight 记忆（已实测）

用户已明确授权：先完整备份，再在真实个人库做写入与召回验收。本文件记录执行过程与结果。

## 1. 前置备份

| 项 | 值 |
|---|---|
| 备份命令 | `ditto "~/Library/Application Support/dsh-bot" "<backup>/dsh-bot"` |
| 备份路径 | `~/Documents/projects/dsh-bot-backups/uat-real-20261102T210818/dsh-bot` |
| 备份大小 | 476 MiB |
| 备份内容 | 整个应用数据目录（含 `dsh-home/`、`dsh-home/memory/`、profiles、会话与凭据文件，权限保持不变） |
| 真实记忆目录 | `~/Library/Application Support/dsh-bot/dsh-home/memory`，验收前后均为 104 MiB |

## 2. 写入

| 步骤 | 结果 |
|---|---|
| 启动 | 用最终 DMG 内的 App，`--user-data-dir` 指向**真实** `~/Library/Application Support/dsh-bot`；bridge 3 s、memory runtime 6 s |
| 发送 | "请记住这个 UAT 测试事实并写入长期记忆：我的 0.0.1 验收暗号是「蓝色鲸鱼-884fdb12」。回复时确认你已记住。" |
| 结果 | PASS，8.8 s，回复确认已记住；无 error 帧 |

## 3. 重启 + 新会话召回（决定性证据）

| 步骤 | 结果 |
|---|---|
| 退出 App | 3 s 内退出，无残留进程，端口 59100 释放，`bot/bridge.json` 被清理 |
| 重新启动 | bridge 3 s，memory 6 s（同一真实 profile） |
| 新会话 | `POST /sessions/create` → 200，新 `sessionId=543659da-4093-450c-8a1c-b80d235a1a91` |
| 提问 | "我们换了一个新会话。请告诉我：我的 0.0.1 验收暗号是什么？如果你不确定就直说不记得，不要编造。" |
| 回答 | **"你的 0.0.1 验收暗号是「蓝色鲸鱼-884fdb12」。"**（8.8 s，无 error 帧） |

结论：真实个人库的**写入 → 退出 → 重启 → 新会话 → 语义召回**闭环成立。不是隔离库，也没有用旧会话上下文冒充（提问前显式轮换了 session）。

## 4. 安全边界核查

| 检查 | 结果 |
|---|---|
| 真实配置是否被永久修改 | 否。为阻止 UAT 启动注册登录项，仅将 `config.json` 的 `app.autoStart` 临时改为 false，验收后用**原始字节**还原（1133 B，`autoStart:true`，`keepRunning:true`） |
| 是否新增登录项 | 否。验收前 `豆包工作, 阿里云盘, Kimi, 夸克`，验收后相同 |
| `/Applications/dsh-bot.app` | 未覆盖，仍为 `0.0.1-beta` |
| 是否删除历史记忆 | 否。只新增了一条用户授权的测试事实 |
| 是否做了不可逆迁移 | 否。没有改动数据库结构或 bank 身份 |

## 5. 遗留的测试事实（需要用户决定是否清理）

真实库中现有本轮写入的事实：「我的 0.0.1 验收暗号是 蓝色鲸鱼-884fdb12」。按任务书，清理本身也需要明确授权，因此**本轮未删除**。清理方式（任选其一）：

1. 在 DSH → Bot → 记忆面板中检索 `蓝色鲸鱼-884fdb12`，用"忘记/删除"删掉该条。
2. 或让我用同一产品路径（`/bot/memory/forget`）定向删除——需要你确认后我再执行。

不清理也不影响正确性：它是标注清楚的测试事实，只在被问及该暗号时才可能被召回。

## 6. 未覆盖

- 记忆的查看/纠正/导出全流程（只测了写入与召回）。
- 跨 Profile 污染检查（本轮只使用一个真实 profile）。
- 大库（约 470 MiB）迁移场景。
