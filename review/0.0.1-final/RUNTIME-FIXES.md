# 运行时缺陷修复（2026-11-03，build `625416e3`）

来源：用户在真实 0.0.1 候选上的 19:00–19:02 使用会话，以及同一时段的语音 Worker / Host 日志。
每一项都按“症状 → 日志证据 → 根因 → 修复 → 回归测试”记录，全部在本轮重建的产物上生效。

## 1. 说完话被当成“迟到识别”，弹出「我听到（尚未发送）」

- **症状**：hold 模式下正常说完一句，气泡提示“尚未发送/可能是环境声”，用户只能点丢弃；丢一次弹一次。
- **证据**：19:00:04、19:01:58、19:02:07、19:02:14 共 4 次 `input.reject`（hold 模式、队列为空、未开 always，草稿只能来自 late-final）；19:02:02.8 起说 2.2 秒，19:02:05.0 停，ASR 只出“对。”，19:02:07 即出现草稿。
- **根因**：Host 在 capture 释放后只等 `drainMs=3000`（`lib/index.js`），ASR 最终结果晚于 3 秒到达就被判为 boundary 之后的迟到 final，只进草稿不提交。
- **修复**：默认 drain 改为 6000 ms（仍可用 `DSH_HOLD_DRAIN_MS` 覆盖）。
- **测试**：`conversation-service` / `conversation-model` 套件保持通过；真实会话行为由用户在下一轮验收确认。

## 2. 开口两三个字就“开始跑了”（barge 误判）

- **症状**：播报刚结束就说话，两个字就被当成打断，音量被压低、录音被提前收尾，后半句丢失。
- **证据**：19:01:53.690 起说 → 0.54 秒后 VAD 停 → 19:01:54.264 `[barge] CONFIRMED ... source=playback-tail`（播放 `:63` 已结束）；本次会话 28 个 barge 候选、11 次 CONFIRMED，全部来自 `playback-tail`；同一播放 10 秒内 6 个候选。
- **根因**：`_start_barge_candidate` 在播放结束后 30 秒内仍把任何 VAD 起音当作“对已完成播放的打断”，并用前两个字的 interim 确认它。
- **修复**：只有播放真的处于打开状态才允许生成 barge 候选；播放结束后的话音作为新的一句话走普通 capture。回声过滤窗口独立为 `DSH_ECHO_TAIL_SECONDS`（默认 6 秒）。
- **测试**：`test_voice_contract.py::test_vad_after_playback_end_never_starts_a_barge`。

## 3. 每次退出都弹“语音连接失败”

- **症状**：正常关闭 Bot 时气泡显示“语音连接失败，请点重试”，并给出诊断 ID。
- **证据**：19:02:16.962 `[host-v2] link failure kind=network type=HostUnavailable: host stream failed: ClientPayloadError`（`TransferEncodingError: Not enough data to satisfy transfer length header`），紧接着 UI 报错。
- **根因**：Host 关闭 SSE 时 worker 仍在接收，单次截断被当成可重试的语音故障。
- **修复**：单一瞬时链路中断只静默重连；连续失败（≥2 次）才上报用户可见错误；退出中的 `_closing` 继续短路。
- **测试**：`test_voice_facts.py::ShutdownNoise`（单次瞬断静默、重复失败才上报）。

## 4. 回复中间有整句没声音

- **症状**：部分回复静音（标题句、发布时间、结论句）。
- **证据**：`reply#6 chars=36 chunks=0`、`reply#8 chars=16 chunks=0`、`reply#17 chars=79 chunks=0`，均 `done_ms≈2ms`；对应文本以“，”开头（流式分句切在逗号前）。
- **根因**：TTS 把“，开头/纯标点/残留 markdown”片段直接发给 DashScope，provider 返回 `response.done` 但零音频；图片语法还会被拆出单独的 “!” 朗读。
- **修复**：新增 `tts_safe_text()`——去掉残留内联 Markdown、去掉首尾逗号等分句残留，纯标点片段直接跳过（不再发空请求）；句子保留原有句末标点。
- **测试**：`test_speech_text.py` 新增片段清洗用例。
- **残余**：provider 侧对极少数句子的空响应仍可能发生（无重试），列入 0.0.2 与本地 STT/TTS 方案一起评估。

## 5. 前台显示“完全权限”，后台实际被收窄

- **症状**：用户在 DSH 里选了“完全权限”，Bot 冷启动后仍按工作区写入 + 逐次审批执行，两处显示不一致。
- **证据**：`bot/permission-migration.json` 记录 18:12:40 一次 `danger-full-access → workspace-write` 迁移；管理块固定写 `permissionPreset: bot-outside-write`；会话 knob 事件显示用户选过 `danger-full-access`，随后又被改回 `workspace-write`。
- **根因**：Bot 冷启动把 profile 托管块重写成固定安全档，且 `applyPermissionPreset()` 只允许收窄；而前台展示的是用户自己的选择。
- **修复**：
  - 托管块默认写 `permissionPreset: user-default`，Host 按“会话里恢复的用户选择 → DSH 默认档位 → 安全档”解析并应用；
  - Bot 设置页新增“权限档位”显式选择（跟随 DSH / 工作区写入 / 完全权限），写入 Bot 配置并进入托管块；
  - 用户已选择的“完全权限”写回配置，冷启动不再被重置，前台与生效权限一致。
- **测试**：`permission-preset.test.mjs`（4 项解析矩阵）、`sandbox-bot-permissions.spec.ts`（托管块输出）。

## 6. 本轮未修、明确留到 0.0.2

- STT 换成本地 SenseVoice（复用 DSH 官方语音插件能力），替代云端 DashScope ASR——用户已确认 0.0.2 再考虑。
- provider 偶发零音频的兜底重试（与本地 TTS 方案一起评估）。
- 语音回复长度约束（单条 60 秒级别偏长）。

## 7. 本轮产物验收（build `625416e3`）

- `verify-local` exit 0：Node 416/416、Vitest 612 passed + 2 skip、Python 107/107、typecheck 5/5、build 9/9。
- 生产构建 exit 0：`PASS packaged source identity: 625416e3…`，`dshBuildDirty=false`。
- 原生验收：base 15/15 PASS；B2 native 9/9 PASS（含 C5）；三轮稳定 3/3（`firstAttemptSuccesses=3`）；门禁 18/18 PASS，`artifactVerified=true`。
- 观察项：C5 的“缺 Memory 负向诊断”子进程在模态提示期间不响应 SIGTERM，由验收脚本的超时兜底终止；诊断输出本身符合预期（PASS）。该退出行为记为 P3，0.0.2 复核。
