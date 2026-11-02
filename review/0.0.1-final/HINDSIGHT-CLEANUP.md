# Hindsight 测试记忆精确删除（用户授权）

删除对象：`蓝色鲸鱼-884fdb12`（0.0.1 跨 Session/重启召回测试写入的唯一测试事实）。用户已明确授权"只删除精确匹配的这一条，不删除其他任何记忆"。

执行时使用的应用：旧候选 `884fdb12` 安装副本（新候选正在重建）；这是纯数据操作，与代码版本无关。

## 1. 删除前检查

| 项 | 值 |
|---|---|
| 真实数据目录 | `~/Library/Application Support/dsh-bot`（`dsh-home` + `memory`） |
| 数据库目录 | `~/Library/Application Support/dsh-bot/dsh-home/memory`，104 MiB |
| 备份 | `~/Documents/projects/dsh-bot-backups/uat-real-20261102T210818/dsh-bot`，476 MiB，8,192 个文件 |
| 备份清单哈希 | 逐文件 SHA-256 清单的 SHA-256：`83680e7b959e31252eb99236605a43a74a6f0db515599bb52a138e2f52b9ae59`（清单文件 `BACKUP-MANIFEST.sha256` 与备份同目录） |
| 数据库可用性 | 应用启动后 bridge 4 s、memory 7 s 就绪；`/health` 200 |
| Profile 身份 | 与历史 UAT 相同的真实 profile（`dsh-home/bot/config.json` SHA-256 `d26369db8bc9fcb89a3d4ce3674d47f6fdbde39836cea4fa0d58ae33f98b44e3`） |

## 2. 精确匹配

通过产品 Host 的只读搜索接口 `POST /memory/search {query:'蓝色鲸鱼-884fdb12'}` 检索：返回 8 条命中（语义检索必然会带出相近记录），其中**恰好 1 条**正文包含精确标记：

| 项 | 值 |
|---|---|
| 记录 ID | `4dbf0655-4a6c-46a3-a41e-6a9e0d2292e3` |
| 内容类型 | 该轮问答 episode（用户提问 + 助手复述暗号），91 字符 |
| 唯一性 | 其余 7 条命中均**不包含**精确标记；内容未被读取/记录（只比较是否包含标记） |

判定：唯一记录、可确认归属本轮测试 → 允许删除。没有发现多条候选、也没有与其他记忆合并的迹象。

## 3. 删除方法与结果

使用产品自带的精确删除接口（非 SQL、非清空 bank、非重建库）：

```
POST /memory/delete {"id":"4dbf0655-4a6c-46a3-a41e-6a9e0d2292e3"}   (Bearer bridge token)
→ {"ok":true,"result":{"deleted":1,"invalidated":1,"deletedDocuments":0,"notFound":[],"verified":true,"remaining":0}}
```

该调用最终落到 sidecar `/delete`（`product/memory/sidecar.mjs:203`）→ Hindsight adapter 的删除路径，属应用正式支持的记录删除机制。

## 4. 删除后验证

| 检查 | 结果 |
|---|---|
| 精确标记是否仍存在 | **不存在**：重新搜索 8 条命中中精确匹配 0 条 |
| 记录总数变化 | 删除前 **73** → 删除后 **72**（恰好 -1，未批量删除） |
| 删除操作自校验 | `verified:true`、`notFound:[]`、`remaining:0` |
| 其他记忆完整性 | 其他 72 条仍在；搜索仍返回 8 条无关命中（未读取内容），未出现批量失效 |
| Bank 正常 | `/memory/list` 200，`/health` 200 |
| 新 Session | `POST /sessions/create` 200，返回新 sessionId |
| App 正常 | v2 snapshot 200，identity productVersion `0.0.1`，execution idle |
| 退出 | 3 s 内退出，无残留进程，端口 59100 释放，`bot/bridge.json` 清理 |
| 真实配置 | 仅为阻止登录项注册而临时关闭 `app.autoStart`，退出后按**原始字节**还原（SHA-256 与删除前一致 `d26369db…`） |
| 登录项 | 前后均为 `豆包工作, 阿里云盘, Kimi, 夸克`，未新增 |

没有为了验证功能而再次向真实库写入新测试事实（保持用户库干净）。

## 5. 回滚方式

若需要恢复该条测试事实（一般不需要）：

```bash
# 先退出应用，再整目录恢复记忆数据（会覆盖删除后新增的任何记忆，务必确认）
osascript -e 'quit app "dsh-bot"'
mv "$HOME/Library/Application Support/dsh-bot/dsh-home/memory" \
   "$HOME/Library/Application Support/dsh-bot/dsh-home/memory.before-restore"
cp -R "$HOME/Documents/projects/dsh-bot-backups/uat-real-20261102T210818/dsh-bot/dsh-home/memory" \
      "$HOME/Library/Application Support/dsh-bot/dsh-home/memory"
```

或只从备份的 Hindsight 存储中检索该 id 并重新写入。备份目录含完整 `dsh-home` 与 `memory`，可按需最小恢复。

## 6. 未触碰

- 其他个人记忆（72 条保持原样，未读取内容）。
- Profile、历史 Session、凭据文件。
- 用户现有 `/Applications/dsh-bot.app`（未覆盖）。
- 真实 Provider 凭据（未读取、未写入任何报告）。
