# 剩余问题与 0.0.2 交接（0.0.1 收尾）

## 1. P0

**无。** 审批专项审计（含独立红队复核）未发现可达的授权绕过、过期审批误批、重复副作用或未确认的持续授权。详见 [APPROVAL-SECURITY-REVIEW.md](APPROVAL-SECURITY-REVIEW.md)。

## 2. P1 / P2（不阻断 0.0.1 候选，登记 0.0.2）

| ID | 问题 | 定级 | 影响 | 最小修复 | 验收方式 |
|---|---|---|---|---|---|
| A4-bubble | 引导（onboarding）激活期间审批气泡被抑制；`publish()` 先写 `visible/lastPayloadKey` 再调被门控的 `show`，导致后续同内容快照永久跳过 | P1（可用性，非安全） | 审批不可见直到 120 s 超时 → 任务被阻塞（fail-closed） | 让审批/问题类 payload 不受引导门控，或在引导结束时强制重绘；或把 `applyKernelSnapshot` 的顺序改为先 `experience.sync` 后 `presentation.applySnapshot` | 真机：任务运行中从菜单触发"重新引导"，再触发一次 escalation，确认气泡出现 |
| A3-1 | `/approval` 的 `policies.grant()` 早于 `registry.resolve()`，决定失败（409）时持久授权已写入 | P2 | 用户看到"失败"但授权存在；范围仍是确认过的精确操作 | 把 grant 移到决定成功之后 | 并发两个 `/approval`（always-allow + allow），第二个 409 时 `approval-grants.json` 不应新增该 key |
| A3-2 | `ask-once` 模式下任意非 reject 决定打开 30 分钟窗口，对**任意** unenforced-write escalation 静默放行，与"始终允许此操作…"文案冲突 | P2（非默认模式） | 选择该模式的用户获得比文案更宽的授权 | 统一文案为"本模式 N 分钟内不再询问"，或窗口只覆盖同一 operation 类别 | 设 `approval.mode='ask-once'`，授权操作 A 后触发不同命令 B，观察是否无气泡放行 |
| A3-3 | `always-allow` 只能经 legacy `/approval`；`confirmExact` 仅客户端断言 | P2（架构） | v2 客户端无法只用 v2 建立持久授权；服务端无法证明二次确认真的呈现给人类 | 增加 v2 grant 命令并在 Host 侧记录确认来源 | 契约测试 + 真机 UI |
| A5-tail | Host 在文本结束时即把 `playback` 置 idle，而 worker 的 `speech.end` 不切断已排队音频；尾音窗口内非语音 `playback.stop` 会被记为 stale | P2 | 快照与真实音频短暂不一致（显示层） | worker 上报真实播放结束事件，或 Host 迟置 idle | 真机测量 `speech.end` 到音频结束的时间差 |
| D-01 | 从只读 DMG 挂载卷直接运行会挂起（无 helper、无 bridge） | P3（使用方式） | 用户可能误判为启动失败 | 文档明确"拖入应用程序后再运行"；可选在首启检测只读卷并提示 | 交付文档复核 |

其它已登记但本轮不动的项（与上一轮 Slop 报告一致）：26 个 pet 死导出裁剪、`nisse/packages/host-integration/lib/` 布局搬迁、跨语言语音错误文案合并、`verify-translation-pairing` 的 10 篇 zh-only 文档、`verify-repository-references` 的策略裁决。

## 3. 0.0.2 交接边界（本轮不实现）

| 项 | 当前状态 | 真实影响 | 依赖 | 目标版本 | 验收标准 |
|---|---|---|---|---|---|
| 审批气泡状态双写治理 | 已定位（见 §2 A4-bubble） | 丢审批、任务阻塞 | 无 | 0.0.2 | 真机复现用例变为 PASS |
| Legacy approval endpoint 迁移/删除 | `always-allow` 仍走 `/approval`；`/questions/answer`、`/task-state` 等仍服务工具链 | 双入口维护成本；grant 语义不在 v2 | v2 grant 命令 + 验收工具链迁移 | 0.0.2 | `/approval` 无生产调用方，或明确标注为唯一 grant 通道 |
| TTS 双状态机治理 | Host 投影 vs worker 真实音频 | 状态保真度 | worker 播放完成事件 | 0.0.2 | 真机打断与尾音测量 |
| Pet 26 个死导出裁剪 | 已列出（`slop-inventory.md` S1-01…S1-08） | 无功能影响 | 无 | 0.0.2 | 门禁 PASS + 资源构建校验 |
| `lib/` 目录布局治理 | 手写源码位于被 `.gitignore` 覆盖的目录 | 新文件可能被静默漏提交 | 打包/测试路径同步 | 0.0.2 | `git add` 不需 `-f` |
| 跨语言语音错误文案统一 | Python 与 JS 各存一份 | 同一错误两种措辞 | worker 统一下发文案 | 0.0.2 | 一致性测试 |
| DS-Bot 选择性接入 | 未开始 | — | Chief/Main Bot 契约 | 0.0.2 | 按 0.0.2 路线图 |
| CUA 接入 | 未开始 | — | 权限模型 | 0.0.2 | 按 0.0.2 路线图 |
| Hindsight 与 DS-Bot 记忆适配 | 未开始 | — | 记忆归属方案 | 0.0.2 起 | 不得出现第二套记忆 |

## 4. 本轮仍未验证（不冒充）

- 真人语音十轮、外放回声、蓝牙耳机、TTS 播放中打断。
- TCC 授权（麦克风/辅助功能/屏幕录制）。
- 物理鼠标穿透、Spaces、多屏、全屏。
- 连续使用 ≥ 30 分钟、网络中断恢复、Worker 恢复、强制结束后的恢复。
- 错误 Key / 网络不可达 / 就地重试的真实故障注入。
- 单选/多选/自由文本问答的真实交互，"始终允许"两步确认与撤销面板的人工确认。
- 主窗口与桌宠双 UI 抢答的物理竞速。

## 5. 已知文档偏差（沿用上一轮，不扩大）

- `verify-translation-pairing`：10 篇 zh-only 产品文档缺英文对与 `.i18n.yaml`。
- `verify-repository-references`：状态索引记录提交身份，与上游"维护文件禁止引用 commit"规则冲突。
- `product/CURRENT-STATUS.md` §1–§9 为 2026-10-31 历史快照，按"历史不得篡改"保留原文；当前结论只看 §0。
