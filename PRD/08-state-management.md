# 8. 状态管理

> 本文件是 PRD/ 文件夹的第 8 部分。如需了解产品全貌请先读 [README.md](./README.md)。
> 上一模块：[07-business-logic.md](./07-business-logic.md) · 下一模块：[09-error-handling.md](./09-error-handling.md)

---

## Store 划分（Zustand，按职责拆分）

| Store | 职责 | 持久化 |
|-------|------|--------|
| `sessionStore` | 当前解读会话（进行中的 reading、对话消息、流式状态） | 临时（内存） |
| `settingsStore` | AI 配置 + 界面语言偏好 | 持久化（localStorage `jaidee.settings`） |

> 用户认证态由 Supabase 客户端 + Next.js 中间件管理，不单列 Zustand store；组件通过 Supabase helper 读取当前用户。

## sessionStore（临时）

```typescript
interface SessionState {
  currentReading: Reading | null;     // 当前查看/生成中的解读
  messages: Message[];                // 当前解读的对话消息
  readingStatus: 'idle' | 'streaming' | 'done' | 'error';
  chatStatus: 'idle' | 'streaming' | 'error';

  // actions
  startReading: (situation: string, locale: 'th' | 'zh') => void; // 创建草稿并置 streaming
  appendReadingText: (chunk: string) => void;                     // 流式追加解读文本
  completeReading: (full: string, summary: string) => void;       // 流结束，置 done
  failReading: () => void;                                        // 置 error
  addMessage: (msg: Message) => void;                             // 追加一条对话消息
  setChatStatus: (s: SessionState['chatStatus']) => void;
  blessCurrent: () => void;                                        // 当前解读祈愿
  reset: () => void;                                               // 清空会话
}
```

- **持久化**：否。会话级状态，刷新即清；落库的解读从 Supabase 重新拉取。

## settingsStore（持久化）

```typescript
interface SettingsState {
  aiConfig: AIConfig;          // 见 05-ai-capabilities.md
  locale: 'th' | 'zh';         // 默认 'th'

  // actions
  setAIConfig: (config: AIConfig) => void;
  setLocale: (locale: 'th' | 'zh') => void;
}
```

- **持久化**：是，通过 Zustand `persist` 中间件写入 localStorage（key `jaidee.settings`）。
- **安全**：`aiConfig.apiKey` 仅存本地，请求时随调用发往自己的 `/api/*`，**不持久化到服务器数据库**。

## 状态流转示例（解读生成）

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> streaming: startReading()
    streaming --> streaming: appendReadingText()
    streaming --> done: completeReading()
    streaming --> error: failReading()
    error --> streaming: 重试 startReading()
    done --> idle: reset() / 离开页面
```

## 状态与数据持久化的关系

- 进行中状态（streaming 文本、临时对话）→ sessionStore（内存）
- 完成后的解读/消息 → Supabase（已登录）或 localStorage 暂存（未登录），见 [06](./06-data-model.md)
- 用户偏好（AI 配置、语言）→ settingsStore（localStorage）

> 原则：**临时交互状态留内存，业务数据落库，用户偏好落本地**——三者不混。
