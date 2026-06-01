# 7. 核心业务逻辑

> 本文件是 PRD/ 文件夹的第 7 部分。如需了解产品全貌请先读 [README.md](./README.md)。
> 上一模块：[06-data-model.md](./06-data-model.md) · 下一模块：[08-state-management.md](./08-state-management.md)

---

## 功能一：AI 泰语个性化解读（P0-1）

### 触发条件
用户在首页 ReadingInput 输入处境并点击"发起解读"。

### 处理流程
```mermaid
flowchart TD
    A[提交处境文本] --> S{安全检查<br/>是否含自伤/绝望信号}
    S -->|是| SAFE[不出占卜<br/>显示关怀+危机支持引导]
    S -->|否| B[创建 reading 草稿<br/>临时 id]
    B --> C[调用 /api/reading 流式]
    C --> D[逐字渲染解读]
    D --> E[流结束 得到 content]
    E --> F[生成 summary]
    F --> G{用户已登录?}
    G -->|是| H[写入 readings 表]
    G -->|否| I[存 localStorage 暂存]
    H --> J[展示祈愿 + 追问入口]
    I --> J
```

### 业务规则
- 处境文本去空白后 ≥1 字符才允许提交
- 解读语气"先共鸣再给希望"，禁止确定性灾难预言、禁止承诺彩票/暴富（见 [05](./05-ai-capabilities.md) Prompt）
- 解读语言 = 当前 locale；summary 用于 chat 上下文与历史卡片展示

### 安全规则（最高优先，所有功能共用）
- 解读与对话两个入口，提交文本先过 **`lib/safety.ts` 自伤/绝望信号检查**（关键词 + 模型判断双重）。命中则：
  - **不生成占卜内容**
  - 显示温柔关怀文案 + 泰国心理援助资源引导（สายด่วนสุขภาพจิต **1323**）
  - 该次不落库为普通解读
- 对应 BRD 风险"情绪安全/伦理风险"，是不可砍的伦理底线。 [#7522481449962851602_4e4aed54]

### 输入输出
- **输入**：situation（string）、locale
- **输出**：Reading.content（流式）、summary
- **副作用**：登录态落库 readings；未登录写 localStorage

---

## 功能二：可追问的情绪陪伴对话（P1-1）

### 触发条件
用户在解读详情页 CompanionChat 输入追问并提交。

### 处理流程
```mermaid
flowchart TD
    A[输入追问] --> S{安全检查}
    S -->|命中| SAFE[关怀+危机支持引导]
    S -->|通过| B[追加 user message]
    B --> C[调用 /api/chat<br/>带 contextSummary + 历史]
    C --> D[流式渲染 AI 回复]
    D --> E[追加 assistant message]
    E --> F{已登录?}
    F -->|是| G[messages 落库]
    F -->|否| H[仅会话内存]
```

### 业务规则
- 对话以"共鸣+打气"为主，不再做新预言（见 [05](./05-ai-capabilities.md) chat Prompt）
- 携带历史消息条数设上限（如最近 10 条）控 token
- 同一安全规则适用

### 输入输出
- **输入**：userMessage、contextSummary、messageHistory
- **输出**：assistant 回复（流式）
- **副作用**：登录态落库 messages

---

## 功能三：本地功德/祈愿语境包装（P0-2）

### 触发条件
① 解读结尾自动带功德/祈愿语（Prompt 保证）；② 用户在 BlessingAction 主动"祈愿（สาธุ）"。

### 处理流程
```mermaid
flowchart TD
    A[解读生成完成] --> B[结尾含祈愿语<br/>Prompt 已保证]
    B --> C[展示 BlessingAction]
    C --> D{用户点击祈愿?}
    D -->|是| E[reading.blessed = true<br/>播放轻仪式反馈]
    D -->|否| F[保持未祈愿]
```

### 业务规则
- 祈愿是轻互动，**不是付费点**，不强制
- `blessed` 一旦为真不可重复（避免刷动作）
- 祈愿元素须真诚，避免亵渎佛教符号（见 [03](./03-design-handoff.md) §3.5） [#7585989775757200661_00bf1f44]

### 输入输出
- **输入**：readingId
- **输出**：blessed 状态变更 + 仪式反馈
- **副作用**：更新 readings.blessed

---

## 边界情况（覆盖 ≥3 种）

1. **空输入/纯表情**：提交按钮禁用或提示"先说说你现在的感受"，不发起 AI 调用。
2. **超长输入**：超字符上限时截断并提示，避免超 token。
3. **AI 流中途失败**：保留已生成片段，给重试入口；连续失败给预置温柔兜底文案（明确非占卜，见 [09](./09-error-handling.md)）。
4. **未登录用户想看历史**：历史页引导登录；当前会话解读仍可在本次内查看。
5. **自伤信号**：走安全规则，不出占卜，给危机支持引导（最高优先）。
6. **重复祈愿**：blessed 已为真则按钮置已完成态。
7. **窄屏键盘遮挡**：移动端输入区聚焦时，确保输入框不被软键盘遮挡（滚动到可视区）。
