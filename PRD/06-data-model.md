# 6. 数据模型

> 本文件是 PRD/ 文件夹的第 6 部分。如需了解产品全貌请先读 [README.md](./README.md)。
> 上一模块：[05-ai-capabilities.md](./05-ai-capabilities.md) · 下一模块：[07-business-logic.md](./07-business-logic.md)

---

## 数据实体

#### Reading（一次解读）
```typescript
interface Reading {
  id: string;            // UUID，主键
  userId: string | null; // 关联用户；未登录为 null（仅本地，不落库）
  situation: string;     // 用户输入的处境文本
  content: string;       // AI 生成的完整解读全文
  summary: string;       // 解读摘要（供 chat 上下文 & 历史卡片展示）
  locale: 'th' | 'zh';   // 生成时的语言
  blessed: boolean;      // 是否已祈愿
  createdAt: Date;
  updatedAt: Date;
}
```

#### Message（陪伴对话单条消息）
```typescript
interface Message {
  id: string;             // UUID，主键
  readingId: string;      // 归属的解读
  role: 'user' | 'assistant';
  content: string;
  createdAt: Date;
}
```

#### Profile（用户档案，扩展 Supabase auth.users）
```typescript
interface Profile {
  id: string;             // = auth.users.id (UUID)
  displayName: string | null;
  preferredLocale: 'th' | 'zh';
  createdAt: Date;
}
```

> AIConfig（见 [05](./05-ai-capabilities.md)）属客户端设置，存 settingsStore（localStorage），**不入库**（含用户 API Key，不上传服务器持久化）。

## 实体关系

```mermaid
erDiagram
    Profile ||--o{ Reading : "has many"
    Reading ||--o{ Message : "has many"
```

- 一个用户（Profile）有多条解读（Reading）
- 一条解读有多条陪伴消息（Message）
- 未登录用户的 Reading 不写库，仅存当前会话（sessionStore）+ 可选 localStorage 暂存

## 建表 SQL（Supabase / Postgres）

```sql
create table profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  display_name text,
  preferred_locale text not null default 'th' check (preferred_locale in ('th','zh')),
  created_at timestamptz not null default now()
);

create table readings (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references profiles(id) on delete cascade,
  situation text not null,
  content text not null,
  summary text not null default '',
  locale text not null default 'th' check (locale in ('th','zh')),
  blessed boolean not null default false,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table messages (
  id uuid primary key default gen_random_uuid(),
  reading_id uuid not null references readings(id) on delete cascade,
  role text not null check (role in ('user','assistant')),
  content text not null,
  created_at timestamptz not null default now()
);

-- RLS：用户只能读写自己的数据
alter table readings enable row level security;
alter table messages enable row level security;
create policy "own readings" on readings
  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "own messages" on messages
  for all using (
    auth.uid() = (select user_id from readings where readings.id = messages.reading_id)
  );
```

## 本地存储（localStorage）

| Key | 数据类型 | 用途 | 过期策略 |
|-----|---------|------|---------|
| `jaidee.settings` | AIConfig + locale | 客户端 AI 配置与语言偏好 | 不过期，用户可清空 |
| `jaidee.lastReading` | Reading（未登录暂存） | 未登录用户的最近一次解读暂存 | 登录后迁移入库或被覆盖 |

## 数据流向

1. 用户输入处境 → `/api/reading` 流式生成 → 前端拿到完整 `content`
2. 生成 `summary`（取解读前 N 句或让模型附带，见 [05](./05-ai-capabilities.md)）
3. **已登录** → 写入 `readings`；**未登录** → 存 `jaidee.lastReading`
4. 追问对话 → `/api/chat` → 每条消息写入 `messages`（已登录）
5. 历史页 → 查询当前用户的 `readings`（按 createdAt 倒序）

> V1 即用 Supabase 落库；未登录态走 localStorage 暂存，登录后可迁移。
