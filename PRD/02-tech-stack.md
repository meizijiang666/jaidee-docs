# 2. 技术栈与环境配置

> 本文件是 PRD/ 文件夹的第 2 部分。如需了解产品全貌请先读 [README.md](./README.md)。
> 上一模块：[01-overview.md](./01-overview.md) · 下一模块：[03-design-handoff.md](./03-design-handoff.md)

---

## 技术栈总览

> 产品形态：移动端优先的响应式 Web 应用。用户拍板采用以下方案。

| 层面 | 选型 | 版本 | 用途 |
|------|------|------|------|
| 前端框架 | Next.js（App Router） | 14.2.x | 核心框架，API Routes 服务端包装 AI 调用、保护 Key |
| 语言 | TypeScript | 5.4.x | 全栈类型安全 |
| 样式方案 | Tailwind CSS | 3.4.x | 移动端优先响应式（具体 token 见 ../DESIGN.md） |
| UI 组件库 | shadcn/ui | latest | 基础组件（按需引入） |
| 状态管理 | Zustand | 4.5.x | 全局状态（会话、设置、i18n） |
| AI SDK | Vercel AI SDK (`ai`) | 3.3.x | AI 模型接入 + 流式响应 |
| 国际化 | next-intl | 3.19.x | 泰语（默认）/中文界面切换 |
| 数据库 + 认证 | Supabase | `@supabase/supabase-js` 2.45.x | 解读历史持久化、用户登录 |
| 部署 | Vercel | — | 托管与部署（与 Next.js 零配置集成） |

> 选型理由（一句话）：Next.js API Routes 服务端包 AI 调用最稳、天生响应式 Web；Vercel AI SDK 让陪伴对话的流式逐字开箱即用；Supabase 一站式给"历史+登录"且免费额度够 MVP；next-intl 支撑泰语主 + 中文切换。**免费额度提醒**：Vercel/Supabase 免费层够验证期，规模化后需评估 AI token 与 DB 用量成本。

## 项目初始化命令

```bash
# 1. 创建项目（移动优先响应式 Web）
npx create-next-app@latest jaidee --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd jaidee

# 2. 核心依赖
npm install ai@^3.3 @ai-sdk/anthropic@^0.0.50 @ai-sdk/openai@^0.0.66
npm install zustand@^4.5
npm install @supabase/supabase-js@^2.45 @supabase/ssr@^0.5
npm install next-intl@^3.19

# 3. shadcn/ui 初始化（样式细节由后续 DESIGN.md 决定）
npx shadcn@latest init

# 4. 本地运行
npm run dev
```

## 项目目录结构

```
src/
├── app/
│   ├── [locale]/                 # next-intl 语言段（th 默认 / zh）
│   │   ├── layout.tsx            # 根布局（注入字体、i18n provider、主题、viewport）
│   │   ├── page.tsx              # 首页 = 解读输入入口（响应式）
│   │   ├── reading/[id]/page.tsx # 单条解读详情 + 追问对话
│   │   ├── history/page.tsx      # 解读历史列表（需登录）
│   │   └── settings/page.tsx     # 设置（AI 配置、语言切换、登录）
│   ├── api/
│   │   ├── reading/route.ts      # AI 解读生成（流式）
│   │   └── chat/route.ts         # 陪伴追问对话（流式）
│   └── globals.css               # 全局样式入口（引用 ../DESIGN.md 的 token）
├── components/
│   ├── ui/                       # shadcn 基础组件
│   ├── reading/                  # ReadingInput / ReadingStream / BlessingAction / ReadingCard
│   └── chat/                     # CompanionChat / MessageBubble
├── lib/
│   ├── ai.ts                     # AI provider 配置与调用封装
│   ├── prompts.ts                # System/User prompt 模板（见 05）
│   ├── safety.ts                 # 自伤信号检查（见 07 安全规则）
│   ├── supabase/                 # client.ts / server.ts
│   └── utils.ts                  # 通用工具
├── hooks/
│   └── useReadingStream.ts       # 封装流式解读 hook
├── stores/
│   ├── sessionStore.ts           # 当前会话状态（临时）
│   └── settingsStore.ts          # AI 配置 + 语言（持久化）
├── types/
│   └── index.ts                  # Reading / Message / AIConfig 等类型
├── i18n/
│   ├── th.json                   # 泰语文案（默认）
│   └── zh.json                   # 中文文案
└── styles/
    └── tokens.css                # CSS 变量占位（由 ../DESIGN.md 填充）
```

## 环境变量

```env
# .env.local 模板

# ---- AI 模型配置 ----
AI_PROVIDER=anthropic                  # anthropic | openai | custom（有默认值）
AI_MODEL=claude-haiku-4-5-20251001     # 默认模型（成本/速度平衡，泰语佳；可换 claude-sonnet-4-6）
AI_API_KEY=                            # ❗用户必须填入
AI_BASE_URL=                           # 自定义 API 地址（可选）
AI_MAX_TOKENS=2048                     # 最大输出 token（有默认值）

# ---- Supabase ----
NEXT_PUBLIC_SUPABASE_URL=              # ❗用户必须填入
NEXT_PUBLIC_SUPABASE_ANON_KEY=         # ❗用户必须填入
SUPABASE_SERVICE_ROLE_KEY=            # ❗服务端用，必须填入

# ---- 其他 ----
NEXT_PUBLIC_APP_NAME=Jaidee
NEXT_PUBLIC_DEFAULT_LOCALE=th          # 默认泰语（有默认值）
```

> 标注 ❗ 的是用户必须配置的；其余有默认值。AI provider 默认 Anthropic Claude（泰语共情质量好），可在设置页改。
