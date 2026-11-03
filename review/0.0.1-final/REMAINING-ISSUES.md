# 剩余问题与 0.0.2 交接（0.0.1 收尾）

## 1. P0

**无。** 审批专项审计（含独立红队复核）未发现可达的授权绕过、过期审批误批、重复副作用或未确认的持续授权。详见 [APPROVAL-SECURITY-REVIEW.md](APPROVAL-SECURITY-REVIEW.md)。

## 2. P1 / P2（不阻断 0.0.1 候选，登记 0.0.2）

| ID | 问题 | 定级 | 影响 | 最小修复 | 验收方式 |
|---|---|---|---|---|---|
| A4-bubble | 引导期审批气泡被抑制 | ~~P1~~ **已修复（0.0.1，`078d0ba7d0`）** | 原为审批不可见直到 120 s 超时 | 已实施：气泡归属规则 + 回归测试；见 D02-APPROVAL-ONBOARDING.md | 纯逻辑回归已 PASS；真机复现列在人工清单 |
| A3-1 | `/approval` 的 `policies.grant()` 早于 `registry.resolve()`，决定失败（409）时持久授权已写入 | P2 | 用户看到"失败"但授权存在；范围仍是确认过的精确操作 | 把 grant 移到决定成功之后 | 并发两个 `/approval`（always-allow + allow），第二个 409 时 `approval-grants.json` 不应新增该 key |
| A3-2 | `ask-once` 时间窗口的授权范围宽于按钮承诺 | ~~P2~~ **已关闭（0.0.1，fail-closed 停用）** | 原为窗口内任意 escalation 放行 | 已实施：有效模式解析为 `ask-each`、决策策略删除时间放行分支、UI 选项禁用并说明；存储值不重写 | 单测覆盖（250/250）；见 ASK-ONCE-SECURITY.md |
| A3-3 | `always-allow` 只能经 legacy `/approval`；`confirmExact` 仅客户端断言 | P2（架构） | v2 客户端无法只用 v2 建立持久授权；服务端无法证明二次确认真的呈现给人类 | 增加 v2 grant 命令并在 Host 侧记录确认来源 | 契约测试 + 真机 UI |
| A5-tail | Host 在文本结束时即把 `playback` 置 idle，而 worker 的 `speech.end` 不切断已排队音频；尾音窗口内非语音 `playback.stop` 会被记为 stale | P2 | 快照与真实音频短暂不一致（显示层） | worker 上报真实播放结束事件，或 Host 迟置 idle | 真机测量 `speech.end` 到音频结束的时间差 |
| D-01 | 从只读 DMG 挂载卷直接运行会挂起（无 helper、无 bridge） | P3（使用方式） | 用户可能误判为启动失败 | 文档明确"拖入应用程序后再运行"；可选在首启检测只读卷并提示 | 交付文档复核 |

其它已登记但本轮不动的项（与上一轮 Slop 报告一致）：26 个 pet 死导出裁剪、`nisse/packages/host-integration/lib/` 布局搬迁、跨语言语音错误文案合并、`verify-translation-pairing` 的 10 篇 zh-only 文档、`verify-repository-references` 的策略裁决。

## 2b. 2026-11-03 运行时轮已修复（真实会话日志驱动）

| ID | 问题 | 状态 | 证据 |
|---|---|---|---|
| RT-1 | 丢弃输入后草稿仍留在 v2 投影，气泡不关、重复丢弃报 409 | **已修复**（`273becaba1`） | 模型/服务回归测试 + 真实 `/v2/command` 活体验证 |
| RT-2 | 播放结束后的正常说话被判成对旧播放的 barge，前两个字即“打断”，句子被切碎 | **已修复**（`625416e3`） | `test_vad_after_playback_end_never_starts_a_barge` |
| RT-3 | ASR final 晚于 3 s drain，被当成“迟到识别”只进草稿 | **已修复**（drain 6 s） | Host 默认值变更 + 单测 |
| RT-4 | 正常退出时误报“语音连接失败”（SSE 截断） | **已修复** | `ShutdownNoise`：瞬时断流静默、连续失败才上报 |
| RT-5 | TTS 对“，开头/纯标点/残留 markdown”片段返回零音频（回复静音、朗读 “!”） | **已修复（清洗 + 跳过空片段）** | `test_speech_text.py` |
| RT-6 | 前台显示“完全权限”，后台被强制收窄 | **已修复** | 设置页“权限档位” + Host 解析 + 托管块；`permission-preset.test.mjs` |

残余（不阻断 0.0.1，登记 0.0.2）：provider 对极少数句子仍可能返回零音频（无重试）；缺 Memory 的负向诊断路径在模态提示期间不响应 SIGTERM（验收 C5 由脚本超时兜底，记为观察项）；语音回复偏长。

## 3. 0.0.2 交接边界（本轮不实现）

> 0.0.1 处置结果：D-02 已修复；`ask-once` 已 fail-closed 停用；`grant` 先写后校验与 `confirmExact` 客户端断言仍是 P2（未改）；TTS 尾音为 P2/DEFERRED；打包含 `tests/src` 与内嵌构建路径为 P3。

> 2026-11-03 追加：用户确认 **STT 改用 DSH 官方本地 SenseVoice 插件**（`speech-to-text-sensevoice` / `voice-input-bundle`，本地 ONNX，不依赖云端 ASR）列入 0.0.2 评估；0.0.1 继续使用现有 Pipecat + DashScope 链路，但已按上文修复尾音/迟到/空片段问题。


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
