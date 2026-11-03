# 回滚说明（0.0.1 收尾）

原则：本轮所有改动都可回滚，没有不可逆的数据迁移，没有覆盖用户原有安装或真实数据（除用户授权的记忆测试事实）。

## 1. 备份清单

| 对象 | 位置 | 大小 | 说明 |
|---|---|---|---|
| 本轮开工前的全部本地分支与 tag | `~/Documents/projects/dsh-bot-backups/0.0.1-final-20261102/pre-work-all-branches.bundle`，SHA-256 `66775e07…` | 59 MB | `git bundle verify` 通过，8 个 ref |
| 本轮最终全部 refs | `~/Documents/projects/dsh-bot-backups/0.0.1-final-20261102/0.0.1-stable-all-refs.bundle` | 约 56 MiB | 收尾时在最终 HEAD 生成，`git bundle verify` 通过（complete history）；确切字节数与 SHA-256 记录在同目录 `0.0.1-stable-all-refs.bundle.sha256` 与 `FINAL-CLOSURE-IDENTITY.txt`（bundle 无法包含自身摘要，故摘要不写进提交） |
| 真实用户数据（UAT 前） | `~/Documents/projects/dsh-bot-backups/uat-real-20261102T210818/dsh-bot` | 476 MiB | `ditto` 整目录，含 `dsh-home/memory`、profiles、凭据文件与权限 |
| 真实 `config.json` 原始字节 | 同上备份内 + `/tmp/real-config-original.json` | 1,133 B | UAT 期间只临时改 `app.autoStart`，已按原字节还原 |
| DMG 交付副本（最终） | `~/Documents/projects/dsh-bot-candidates/0.0.1-stable-625416e3/` | 702,198,085 B | SHA-256 `2cd451e6…`，源码 = 构建 = `625416e3` |
| 旧版回滚镜像 | `~/Documents/projects/nisse/dist/rc3-closure/dsh-bot-0.0.1-beta-mac-arm64-unsigned.dmg` | 780,327,376 B | SHA-256 `6dc0db38…`，已核对与旧安装 asar/二进制一致；旧候选目录已按“只保留最新”清理 |
| 旧安装 `/Applications/dsh-bot.app` | 原地保留 | — | 版本 `0.0.1-beta`，未覆盖 |

## 2. 代码回滚

```bash
cd ~/Documents/projects/dsh-bot-final
git log --oneline 7bb579554f..HEAD   # 本轮全部提交；HEAD 是 work/0.0.1-release 的收尾提交
git diff --stat 7bb579554f..HEAD      # 本轮全部改动（只有两个提交改生产源码）
git reset --hard 7bb579554f    # 只回滚到本轮起点（会丢弃工作树改动，确认后再执行）
```

或从 bundle 恢复：

```bash
git bundle verify ~/Documents/projects/dsh-bot-backups/0.0.1-final-20261102/0.0.1-stable-all-refs.bundle
git fetch ~/Documents/projects/dsh-bot-backups/0.0.1-final-20261102/0.0.1-stable-all-refs.bundle 'refs/heads/*:refs/remotes/restore/*'
```

本轮提交按主题独立可回滚，逐个 `git revert` 即可，且都不触碰远端：

| 提交 | 内容 | 类别 |
|---|---|---|
| `fdc62aeb20` | 工程与安全修复 + 版本冻结 0.0.1 | 源码 |
| `884fdb12cd` | Phase 0 审计报告 | 文档 |
| `95d9c50e8d` | 验收脚本改为比对声明版本 | 工具 |
| `36199bda6e` | 状态与交付文档 | 文档 |
| `876d044695` | 审批决策矩阵测试 | 测试 |
| `5d02330445` | 审批审计 / 产物身份 / 真实 UAT 记录 | 文档 |
| `c36cc316f9` | 修正产物差异与实测计数 | 文档 |
| `078d0ba7d0` | D-02 修复（onboarding 期间显示阻塞审批）+ 退役 ask-once 定时窗口 | 源码 |
| `42052107cc` | D-02 / ask-once / 记忆清理的证据文档（即构建提交） | 文档 |
| `f808f3a502` | 重建候选与验收记录 | 文档 |
| `0c5828cd0f` / 收尾提交 | 构建后文档差异、交付与回滚定稿、checkpoint | 文档 |

注意：只有 `fdc62aeb20` 与 `078d0ba7d0` 改生产源码；其余均为文档/测试/工具。产物绑定 `42052107`，其后的提交不进入产物。

## 3. 应用回滚

1. 退出当前 App（Dock/菜单栏退出，或 `osascript -e 'quit app "dsh-bot"'`）。
2. 如需退回旧版：把 `/Applications/dsh-bot.app` 替换为旧副本（备份区或旧 DMG 中），不要删除旧的 `/Applications/dsh-bot.app` 之外的历史副本。
3. 如需恢复用户数据：用备份区的 `dsh-bot` 目录覆盖 `~/Library/Application Support/dsh-bot`（先再次备份当前状态）。
4. 启动旧版确认。

## 4. 本轮实际触碰过的系统状态

| 对象 | 变化 | 是否已还原 |
|---|---|---|
| `~/Library/Application Support/dsh-bot/dsh-home/bot/config.json` | 临时 `app.autoStart=false`（阻止 UAT 启动注册登录项） | 已按原始字节还原（1133 B，`autoStart:true`） |
| 系统登录项 | 无变化（前后均为 `豆包工作, 阿里云盘, Kimi, 夸克`） | 无需还原 |
| 真实 Hindsight 库 | 新增一条标注清楚的测试事实（暗号 `蓝色鲸鱼-884fdb12`） | **未删除**，需用户授权后清理 |
| 用户运行中的 UAT 实例 | 按用户授权优雅退出一次 | 用户可随时重新启动 |
| `~/uat-approval-probe.txt` | UAT 审批副作用文件（12 B） | 可安全删除 |
| `~/uat-rejected-probe.txt` | 未生成（拒绝路径验证） | — |
| `/tmp/uat-approval-probe.txt` | UAT 工具执行副作用（6 B） | 可安全删除 |

## 5. 回滚测试事实（需用户授权）

任选其一：

1. 在 DSH → Bot → 记忆面板检索 `蓝色鲸鱼-884fdb12`，删除该条。
2. 授权我用产品路径 `POST /bot/memory/forget` 定向删除。

不清理不影响功能：该事实只在被问及该暗号时可能被召回。


## 6. 最终候选（42052107）追加说明

- 产物重建后，旧候选 `884fdb12` 仍完整保留（DMG + 证据），可作为回滚目标。
- 回滚到旧候选不需要恢复代码：直接使用旧 DMG；源码层面可用 `git checkout 884fdb12` 或从 Bundle 恢复。
- 本轮唯一的数据侧变更是按用户授权删除真实 Hindsight 中的一条测试事实（可从前置备份恢复，见 HINDSIGHT-CLEANUP.md）。
