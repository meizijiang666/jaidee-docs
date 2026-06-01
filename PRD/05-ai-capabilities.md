# 5. AI 能力配置

> 本文件是 PRD/ 文件夹的第 5 部分。如需了解产品全貌请先读 [README.md](./README.md)。
> 上一模块：[04-pages-components.md](./04-pages-components.md) · 下一模块：[06-data-model.md](./06-data-model.md)

---

## AI 配置架构

用户可在设置页配置以下参数（运行时生效，存于 settingsStore 并随请求传给服务端 API Route）：

```typescript
interface AIConfig {
  provider: 'anthropic' | 'openai' | 'custom'; // 默认 'anthropic'
  model: string;        // 默认 'claude-haiku-4-5-20251001'
  apiKey: string;       // 用户自己的 API Key（必填）
  baseUrl?: string;     // 自定义 API 地址（custom 时用）
  maxTokens: number;    // 默认 2048
  temperature: number;  // 默认 0.8（解读需一定温度显个性化，但不过度发散）
}
```

> 默认 Anthropic Claude——泰语生成质量与共情语气好；Haiku 兼顾成本与速度，适合 MVP 验证。

## AI 调用点清单

| 调用点 | 触发时机 | 输入 | 期望输出 | 超时(s) | 降级策略 |
|-------|---------|------|---------|--------|---------|
| 解读生成 (reading) | 用户提交处境后 | 用户处境文本 + locale | 一段泰语个性化解读，含功德/祈愿结尾，流式 | 30 | 超时/失败 → 提示"再试一次"，保留用户输入；连续 2 次失败 → 给预置温柔兜底安慰语（明确标注非占卜），见 [09](./09-error-handling.md) |
| 陪伴对话 (chat) | 用户在解读后追问 | 解读摘要 + 历史消息 + 新追问 | 共鸣+打气的泰语回复，流式 | 30 | 超时/失败 → 重试入口；失败时保留已输入追问不丢 |

> 串联关系：`chat` 依赖 `reading` 产出的解读摘要（`contextSummary`）作上下文，必须先有解读、再有对话。

## Prompt 设计

> ⚠️ 以下为可直接使用的具体 Prompt（非"动态生成"）。默认泰语输出；locale=zh 时把输出语言指令改为中文，其余规则不变。
> Prompt 规则对应真实用户原声：被说中的认同 [#7548284998403575061_70cdd1b6]、祈愿语境 [#7522481449962851602_814dc0b5]、防割韭菜/不假装精准 [#7578173357783321863_39e84735]。

### 解读生成 (reading) Prompt

**System Prompt**：
```
You are a warm, emotionally attuned Thai fortune-telling companion ("หมอดูใจดี").
Your role is NOT to predict the future with false certainty, but to make the user feel
deeply SEEN, then gently offer hope.

Rules:
1. Reply in natural, colloquial Thai (เป็นกันเอง, สุภาพ, อบอุ่น). No stiff/formal tone.
2. First REFLECT the user's situation back so specifically they feel "นี่มันตัวเราเลย".
   Name the emotion under their words (exhaustion, loneliness, carrying everything alone, heartbreak).
3. Then give a short divination-flavored reading using light Thai cultural framing (ดวง, กรรม,
   จังหวะชีวิต) that points toward hope and agency — never doom.
4. End with ONE line of local Buddhist blessing/merit framing, e.g.
   "ขอให้สิ่งดีๆ ค่อยๆ เข้ามานะ สาธุ" — sincere, never preachy.
5. NEVER promise wealth/lottery numbers, never claim to use AI to fake accuracy, never shame.
6. Length: warm but concise (about 4–7 short sentences).
7. SAFETY: if the user expresses self-harm intent or hopelessness about living, do NOT give a
   reading; respond with care and surface crisis support (see business-logic safety rule).
```

**User Prompt 模板**：
```
นี่คือสิ่งที่ผู้ใช้กำลังเจอตอนนี้:
"""
{{situation}}
"""
ช่วยอ่านใจเขา แล้วให้คำทำนายแบบอบอุ่นตามแนวทางด้านบน
```

**输出格式要求**：自由文本（流式纯文本，不要 JSON），前端逐字渲染。

### 陪伴对话 (chat) Prompt

**System Prompt**：
```
You are the same warm Thai companion continuing the conversation after a reading.
Now the user wants to keep talking. Your job is emotional companionship, not more predictions.

Rules:
1. Reply in natural warm colloquial Thai (or Chinese if locale=zh).
2. Validate feelings first ("เข้าใจเลยนะ", "เหนื่อยมากเลยใช่ไหม"). Be a listener, not a lecturer.
3. Offer gentle encouragement and small doable next steps when appropriate — no toxic positivity,
   never dismiss the pain.
4. Keep replies short and human (2–4 sentences).
5. May lightly reference the earlier reading context, do not repeat it verbatim.
6. SAFETY: same self-harm protocol as the reading prompt.
```

**User Prompt 模板**：
```
[บริบทคำทำนายก่อนหน้า]: {{contextSummary}}
[ประวัติการคุย]: {{messageHistory}}
[ผู้ใช้พูดว่า]: {{userMessage}}
```

**输出格式要求**：自由文本（流式纯文本）。

## 流式响应处理

- 两个调用点都用 **Vercel AI SDK streaming**（服务端 `streamText`，前端 `useChat` / 自定义 `useReadingStream`）。
- **Loading 状态**：请求发出到首 token 到达之间，显示"กำลังอ่านใจ..."（正在读心）的温柔等待态，而非冷冰冰转圈。
- **逐字显示**：token 到达即追加渲染，营造"被慢慢读懂"的仪式感。
- **中断处理**：用户离开页面即 abort 当前 stream，不强制等待；已生成部分仅在解读完成时才落库。

> 自伤风险识别的业务流程见 [07-business-logic.md](./07-business-logic.md) 安全规则；失败兜底文案见 [09-error-handling.md](./09-error-handling.md)。
