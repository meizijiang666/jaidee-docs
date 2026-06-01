# 4. 页面与组件清单

> 本文件是 PRD/ 文件夹的第 4 部分。如需了解产品全貌请先读 [README.md](./README.md)。
> 上一模块：[03-design-handoff.md](./03-design-handoff.md) · 下一模块：[05-ai-capabilities.md](./05-ai-capabilities.md)

---

## 页面路由

> 响应式 Web，所有页面在 `[locale]` 段下（next-intl），locale ∈ { th（默认）, zh }。同一套页面自适应手机/桌面。

| 路由 | 页面名称 | 文件路径 | 功能描述 | 布局 |
|------|---------|---------|---------|------|
| /{locale} | 首页（解读入口） | app/[locale]/page.tsx | 输入处境、发起解读 | 默认响应式布局 |
| /{locale}/reading/[id] | 解读详情 + 陪伴对话 | app/[locale]/reading/[id]/page.tsx | 流式解读、追问对话、祈愿 | 默认响应式布局 |
| /{locale}/history | 解读历史 | app/[locale]/history/page.tsx | 已登录用户的历史列表 | 默认响应式（需登录） |
| /{locale}/settings | 设置 | app/[locale]/settings/page.tsx | AI 配置、语言切换、登录 | 默认响应式布局 |

## 组件树

```
RootLayout ([locale]/layout.tsx)
├── LocaleProvider (next-intl)
├── Header (语言切换 + 登录态)
└── page 内容
    ├── HomePage
    │   └── ReadingInput
    ├── ReadingDetailPage
    │   ├── ReadingStream
    │   ├── BlessingAction
    │   └── CompanionChat
    │       └── MessageBubble (×N)
    ├── HistoryPage
    │   └── ReadingCard (×N)
    └── SettingsPage
        ├── AIConfigForm
        └── LanguageSwitcher
```

## 核心组件定义

#### ReadingInput
- **文件路径**：`components/reading/ReadingInput.tsx`
- **职责**：让用户用泰语自由文本说出此刻处境，并发起解读。
- **Props**：
  ```typescript
  interface ReadingInputProps {
    onSubmit: (situation: string) => void; // 提交处境后回调
    isPending: boolean;                    // 解读生成中，禁用输入
    placeholder?: string;                  // i18n 占位引导语
  }
  ```
- **内部状态**：`situation: string`（受控输入）
- **依赖**：useTranslations（next-intl）、ui/Textarea、ui/Button
- **交互行为**：
  - 用户输入处境 → 实时受控更新 `situation`
  - 用户点击"发起解读" → 系统校验非空（去空白 ≥1 字符）→ 调用 `onSubmit`
  - 当 `isPending` 为真 → 系统禁用输入框与按钮，按钮显示加载态

#### ReadingStream
- **文件路径**：`components/reading/ReadingStream.tsx`
- **职责**：以流式逐字展示 AI 生成的个性化解读（含功德/祈愿结尾）。
- **Props**：
  ```typescript
  interface ReadingStreamProps {
    readingId: string;        // 关联解读记录 id
    initialSituation: string; // 用户输入处境，用于触发生成
    onComplete: (fullText: string) => void; // 流式结束回调（用于保存）
  }
  ```
- **内部状态**：经 `useReadingStream` hook 管理 `text` / `status`（idle | streaming | done | error）
- **依赖**：hooks/useReadingStream、ui/Skeleton
- **交互行为**：
  - 组件挂载 → 系统自动向 `/api/reading` 发起流式请求
  - 流式 token 到达 → 系统逐字追加显示
  - 流结束 → 系统调用 `onComplete(fullText)` 持久化
  - 出错 → 系统显示重试入口（见 [09-error-handling.md](./09-error-handling.md)）

#### BlessingAction
- **文件路径**：`components/reading/BlessingAction.tsx`
- **职责**：解读后的本地化"祈愿/功德"轻互动（合十 สาธุ）。
- **Props**：
  ```typescript
  interface BlessingActionProps {
    readingId: string;
    onBless: () => void; // 祈愿动作回调
    blessed: boolean;    // 是否已祈愿（避免重复）
  }
  ```
- **内部状态**：无（受控）
- **依赖**：useTranslations、ui/Button
- **交互行为**：
  - 用户点击"祈愿（สาธุ）" → 系统触发 `onBless`，播放轻仪式反馈（动效见 ../DESIGN.md）
  - 当 `blessed` 为真 → 系统切换为已祈愿态，不可重复

#### CompanionChat
- **文件路径**：`components/chat/CompanionChat.tsx`
- **职责**：解读之后的可追问情绪陪伴对话（流式）。
- **Props**：
  ```typescript
  interface CompanionChatProps {
    readingId: string;      // 对话归属的解读
    contextSummary: string; // 解读全文摘要，作为对话上下文
  }
  ```
- **内部状态**：`messages: Message[]`（见 [06-data-model.md](./06-data-model.md)）、`input: string`、`status`
- **依赖**：Vercel AI SDK `useChat`、components/chat/MessageBubble
- **交互行为**：
  - 用户输入追问并提交 → 系统调用 `/api/chat`（带 contextSummary + 历史）→ 流式回复
  - 系统以共鸣+打气语气呈现回复（语气规则见 [05-ai-capabilities.md](./05-ai-capabilities.md)）

#### MessageBubble
- **文件路径**：`components/chat/MessageBubble.tsx`
- **职责**：单条对话气泡（用户 / AI 两种角色）。
- **Props**：
  ```typescript
  interface MessageBubbleProps {
    role: 'user' | 'assistant';
    content: string;
    isStreaming?: boolean; // AI 气泡是否仍在流式
  }
  ```
- **内部状态**：无
- **依赖**：无（纯展示）
- **交互行为**：仅展示；AI 流式时系统显示打字指示。

#### ReadingCard
- **文件路径**：`components/reading/ReadingCard.tsx`
- **职责**：历史列表中的单条解读卡片。
- **Props**：
  ```typescript
  interface ReadingCardProps {
    reading: Pick<Reading, 'id' | 'situation' | 'summary' | 'createdAt'>;
    onOpen: (id: string) => void;
    onDelete: (id: string) => void;
  }
  ```
- **内部状态**：无
- **依赖**：useTranslations、ui/Card
- **交互行为**：
  - 用户点击卡片 → 系统 `onOpen(id)` 跳转详情
  - 用户点击删除 → 系统二次确认 → `onDelete(id)`

#### AIConfigForm
- **文件路径**：`components/settings/AIConfigForm.tsx`
- **职责**：让用户配置 AI provider / model / key 等（运行时生效）。
- **Props**：
  ```typescript
  interface AIConfigFormProps {
    initialConfig: AIConfig;            // 见 05-ai-capabilities.md
    onSave: (config: AIConfig) => void;
  }
  ```
- **内部状态**：受控表单字段
- **依赖**：settingsStore、ui/Input、ui/Select
- **交互行为**：用户填写并保存 → 系统写入 settingsStore（持久化）→ 后续 AI 调用读取。

#### LanguageSwitcher
- **文件路径**：`components/settings/LanguageSwitcher.tsx`
- **职责**：切换界面语言（th / zh）。
- **Props**：
  ```typescript
  interface LanguageSwitcherProps {
    current: 'th' | 'zh';
    onChange: (locale: 'th' | 'zh') => void;
  }
  ```
- **内部状态**：无
- **依赖**：next-intl router
- **交互行为**：用户选择语言 → 系统切换 locale 路由段并持久化偏好。

> 注：所有面向用户的文案均走 i18n（th.json / zh.json），组件内不硬编码泰语/中文字符串。
