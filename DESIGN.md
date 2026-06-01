# Jaidee (ใจดี) — 设计规范 (DESIGN.md)

> 最后更新：2026-05-31
> 上游来源：PRD/03-design-handoff.md + PRD/04-pages-components.md（继承模式）
> 交互档位：L1 静态优雅（用户指定）
> 证据等级：🟡 有限——继承自 🟡 的 PRD/BRD/MRD；视觉风格方向由用户确认（现代克制），具体 token 由 design-spec 推断，待真实用户测试验证

---

## 1. 设计基调

- **氛围关键词**：现代克制、低刺激、暖中带静、被温柔接住、深夜里的一盏小灯
- **一句话定调**：一个冷静、不喧哗的深色界面，结构极简克制，但用偏暖的低饱和点缀让人感到被接住、不被评判。
- **目标用户视角**：向情绪低谷、深夜独处、单手握手机的泰语用户说话——他们需要平静和安全感，不需要花哨或催促。
- **目标地区/语言**：泰国 / 泰语（th，默认）+ 中文（zh-CN）切换。
- **风格取舍说明**：用户选「现代克制」为主骨架；为满足 PRD §3.5「温暖/安全感/希望」，点缀色取**偏暖的低饱和**而非纯冷工业灰；「本地虔诚」靠祈愿组件细节体现，**不用俗艳金色**（PRD §3.5 明确避免）。

---

## 2. 色彩系统

> 暗色优先（PRD §3.5）。以暗色为默认主题，亮色为可选降级。所有颜色走 CSS 变量，零硬编码。

```css
:root {
  /* ===== 暗色主题（默认） ===== */
  /* 背景层 */
  --color-bg: #14151A;            /* rgb: 20,21,26   —— 深夜中性墨蓝，非纯黑，减少刺眼 */
  --color-surface: #1D1F26;       /* rgb: 29,31,38   —— 卡片/对话气泡底 */
  --color-surface-raised: #262932;/* rgb: 38,41,50   —— 浮起层（输入框、弹层） */

  /* 文字 */
  --color-text: #ECEAE3;          /* rgb: 236,234,227 —— 暖白（偏暖，非冷白） */
  --color-text-muted: #9A968C;    /* rgb: 154,150,140 —— 次要文字，暖灰 */
  --color-text-faint: #6B685F;    /* rgb: 107,104,95  —— 占位/禁用文字 */

  /* 边框/分隔 */
  --color-border: #2F323B;        /* rgb: 47,50,59 */
  --color-border-strong: #3D414C; /* rgb: 61,65,76 */

  /* 强调色：偏暖的低饱和琥珀（营火感，非俗艳金） */
  --color-accent: #C99A6A;        /* rgb: 201,154,106 —— 主强调，温暖营火橙 */
  --color-accent-hover: #D8AC7E;  /* rgb: 216,172,126 */
  --color-accent-soft: #2A2218;   /* rgb: 42,34,24    —— 强调色的暗底（用于祈愿高亮背景） */

  /* 祈愿/虔诚专用（克制的月光青，区别于强调暖色，用于 BlessingAction 仪式反馈） */
  --color-blessing: #8FB0A6;      /* rgb: 143,176,166 —— 低饱和月光青绿 */
  --color-blessing-glow: rgba(143,176,166,0.18);

  /* 语义色（低饱和，避免刺眼） */
  --color-success: #7FA87C;       /* rgb: 127,168,124 */
  --color-warning: #C9A24A;       /* rgb: 201,162,74 */
  --color-danger: #C77B6B;        /* rgb: 199,123,107 —— 危机/错误，柔和非警报红 */

  /* AI 流式光标 */
  --color-stream-cursor: #C99A6A;

  /* 强调色按钮上的文字色（暖深底，保证 AA 对比） */
  --color-on-accent: #1A140D;     /* rgb: 26,20,13 */
}

/* ===== 亮色主题（可选降级；用户系统偏好亮色或手动切换时） ===== */
:root[data-theme="light"] {
  --color-bg: #F6F4EF;            /* rgb: 246,244,239 —— 暖米白 */
  --color-surface: #FFFFFF;       /* rgb: 255,255,255 */
  --color-surface-raised: #FBFAF6;/* rgb: 251,250,246 */
  --color-text: #2A2820;          /* rgb: 42,40,32 */
  --color-text-muted: #6E6A5E;    /* rgb: 110,106,94 */
  --color-text-faint: #A8A498;    /* rgb: 168,164,152 */
  --color-border: #E4E0D6;        /* rgb: 228,224,214 */
  --color-border-strong: #D2CCBE; /* rgb: 210,204,190 */
  --color-accent: #B07F4E;        /* rgb: 176,127,78  —— 亮底上加深以保 AA 对比 */
  --color-accent-hover: #9C6E3F;  /* rgb: 156,110,63 */
  --color-accent-soft: #F0E6D6;   /* rgb: 240,230,214 */
  --color-on-accent: #FFFFFF;     /* rgb: 255,255,255 —— 亮色下深琥珀按钮配白字 */
  --color-blessing: #5E8076;      /* rgb: 94,128,118 */
  --color-blessing-glow: rgba(94,128,118,0.15);
  --color-success: #5C8259;
  --color-warning: #A07E2E;
  --color-danger: #B5604E;
  --color-stream-cursor: #B07F4E;
}
```

> 对比度自检（暗色）：`--color-text #ECEAE3` on `--color-bg #14151A` 对比度 ≈ 13:1（远超 WCAG AA 4.5:1）；`--color-text-muted #9A968C` on `#14151A` ≈ 5.4:1（过 AA 正文）。

---

## 3. 字体系统

### 字体引入（Next.js `next/font` 方式，对应 PRD 技术栈 02-tech-stack.md）

```ts
// src/app/[locale]/layout.tsx
import { Noto_Sans_Thai, Noto_Sans_SC } from 'next/font/google';

export const notoThai = Noto_Sans_Thai({
  subsets: ['thai'],
  weight: ['400', '500', '600', '700'],
  variable: '--font-thai',
  display: 'swap',
});

export const notoSC = Noto_Sans_SC({
  subsets: ['latin'],          // SC 子集体积大，按需加载
  weight: ['400', '500', '700'],
  variable: '--font-sc',
  display: 'swap',
});
// body className 同时挂两个变量：`${notoThai.variable} ${notoSC.variable}`
```

### 备用 CSS @import（若不走 next/font）

```css
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@400;500;600;700&family=Noto+Sans+SC:wght@400;500;700&display=swap');
```

### 字体族变量

```css
:root {
  --font-thai: 'Noto Sans Thai', sans-serif;     /* 泰语主字体 */
  --font-sc: 'Noto Sans SC', sans-serif;          /* 中文 */
  --font-ui: var(--font-thai), var(--font-sc), system-ui, sans-serif; /* 默认 UI 栈 */
}
/* locale=zh 时 body 设 font-family: var(--font-sc), var(--font-thai), system-ui; */
```

### 字号层级（移动端优先基准）

| 用途 | 字号 | 行高 | 字重 |
|------|------|------|------|
| H1（页面主标题/品牌） | 28px | 1.4 | 600 |
| H2（区块标题） | 22px | 1.45 | 600 |
| H3（卡片标题） | 18px | 1.5 | 500 |
| Body（解读正文、对话） | 16px | 1.8 | 400 |
| Body-large（首页引导语） | 17px | 1.8 | 400 |
| Caption（时间戳、辅助） | 13px | 1.6 | 400 |

> **非拉丁文规则（泰语/中文必守）**：正文行高 ≥ 1.7（本规范解读正文取 1.8，因泰语有上下叠加符号需更高行高）；字距 `letter-spacing: 0.01em`（泰语不宜过大字距）；正文字号 ≥ 15px（本规范取 16px）。解读正文是核心阅读场景，务必保证舒适。

---

## 4. 组件样式（覆盖 PRD/04-pages-components.md 全部 8 个组件）

> 全部走 CSS 变量；每个含 default/hover/focus/disabled 状态。圆角/间距见第 5 节梯度。

### 4.1 Button（通用按钮，用于发起解读、保存、登录等）

```css
.btn {
  font-family: var(--font-ui);
  font-size: 16px;
  font-weight: 500;
  padding: 12px 24px;            /* 8px 栅格 */
  border-radius: 12px;
  border: 1px solid transparent;
  background: var(--color-accent);
  color: var(--color-on-accent);  /* 暖深底，保证按钮文字 AA 对比 */
  transition: background 200ms ease-out, transform 120ms ease-out;
  min-height: 48px;               /* 移动端触控目标 ≥44px */
  cursor: pointer;
}
.btn:hover { background: var(--color-accent-hover); }
.btn:active { transform: scale(0.98); }
.btn:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}
.btn:disabled {
  background: var(--color-surface-raised);
  color: var(--color-text-faint);
  cursor: not-allowed;
}
/* 次要按钮（祈愿、保存等轻动作） */
.btn--ghost {
  background: transparent;
  border-color: var(--color-border-strong);
  color: var(--color-text);
}
.btn--ghost:hover { background: var(--color-surface-raised); }
```

### 4.2 Card（ReadingCard 历史卡片 / 解读容器底）

```css
.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 16px;
  padding: 20px;
  transition: border-color 200ms ease-out, transform 200ms ease-out;
}
.card:hover { border-color: var(--color-border-strong); transform: translateY(-2px); }
.card:focus-within { border-color: var(--color-accent); }
/* 禁用/已删除态淡出 */
.card[aria-disabled="true"] { opacity: 0.5; pointer-events: none; }
```

### 4.3 Input / Textarea（ReadingInput 处境输入 / CompanionChat 追问 / AIConfigForm）

```css
.input, .textarea {
  width: 100%;
  font-family: var(--font-ui);
  font-size: 16px;               /* ≥16px 防 iOS 缩放 */
  line-height: 1.8;
  color: var(--color-text);
  background: var(--color-surface-raised);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  padding: 16px;
  transition: border-color 200ms ease-out, box-shadow 200ms ease-out;
}
.textarea { min-height: 120px; resize: vertical; }
.input::placeholder, .textarea::placeholder { color: var(--color-text-faint); }
.input:hover, .textarea:hover { border-color: var(--color-border-strong); }
.input:focus, .textarea:focus {
  outline: none;
  border-color: var(--color-accent);
  box-shadow: 0 0 0 3px rgba(201,154,106,0.15);  /* 暖光晕，安全感 */
}
.input:disabled, .textarea:disabled {
  opacity: 0.6; cursor: not-allowed; background: var(--color-surface);
}
```

### 4.4 Nav / Header（语言切换 + 登录态）

```css
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  background: rgba(20,21,26,0.85);   /* --color-bg 半透明 */
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--color-border);
  position: sticky; top: 0; z-index: 10;
}
.nav-link { color: var(--color-text-muted); transition: color 200ms ease-out; }
.nav-link:hover, .nav-link:focus-visible { color: var(--color-text); }
.nav-link[aria-current="page"] { color: var(--color-accent); }
```

### 4.5 ReadingStream（解读流式展示 + 逐字光标）

```css
.reading-stream {
  font-size: 16px;
  line-height: 1.8;
  color: var(--color-text);
  white-space: pre-wrap;
}
/* 流式逐字光标（呼吸闪烁，营造"被慢慢读懂"的仪式感） */
.reading-stream__cursor {
  display: inline-block;
  width: 2px; height: 1.1em;
  background: var(--color-stream-cursor);
  margin-left: 2px;
  animation: blink 1s steps(2, start) infinite;
  vertical-align: text-bottom;
}
/* 解读结尾的祈愿语，柔和区分 */
.reading-stream__blessing {
  margin-top: 16px;
  color: var(--color-blessing);
  font-weight: 500;
}
```

### 4.6 MessageBubble（对话气泡，用户 / AI 两态）

```css
.bubble {
  max-width: 85%;
  padding: 12px 16px;
  border-radius: 16px;
  font-size: 16px;
  line-height: 1.7;
}
.bubble--user {
  align-self: flex-end;
  background: var(--color-accent-soft);
  color: var(--color-text);
  border-bottom-right-radius: 4px;
}
.bubble--assistant {
  align-self: flex-start;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-bottom-left-radius: 4px;
}
/* AI 流式打字指示 */
.bubble--assistant[data-streaming="true"]::after {
  content: '…'; color: var(--color-text-muted); animation: blink 1.2s infinite;
}
```

### 4.7 BlessingAction（祈愿轻互动 — 本地虔诚的仪式感）

```css
.blessing {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 20px;
  border-radius: 999px;
  border: 1px solid var(--color-blessing);
  color: var(--color-blessing);
  background: transparent;
  transition: background 240ms ease-out, box-shadow 240ms ease-out;
}
.blessing:hover { background: var(--color-blessing-glow); }
.blessing:focus-visible { outline: 2px solid var(--color-blessing); outline-offset: 2px; }
/* 已祈愿态：柔和月光晕，不可重复 */
.blessing[data-blessed="true"] {
  background: var(--color-blessing-glow);
  box-shadow: 0 0 20px var(--color-blessing-glow);
  cursor: default;
}
```

### 4.8 AIConfigForm / LanguageSwitcher（设置页表单与切换）

```css
.field-group { display: flex; flex-direction: column; gap: 8px; margin-bottom: 24px; }
.field-label { font-size: 13px; color: var(--color-text-muted); }
.select {
  font-size: 16px; padding: 12px 16px; border-radius: 12px;
  background: var(--color-surface-raised);
  border: 1px solid var(--color-border); color: var(--color-text);
}
.select:focus { outline: none; border-color: var(--color-accent); }
/* 语言切换：分段控件 */
.lang-switch { display: inline-flex; border: 1px solid var(--color-border); border-radius: 999px; padding: 2px; }
.lang-switch__option { padding: 6px 16px; border-radius: 999px; color: var(--color-text-muted); }
.lang-switch__option[aria-pressed="true"] { background: var(--color-accent-soft); color: var(--color-text); }
```

---

## 5. 布局原则

- **断点**（移动端优先，先写小屏再 min-width 加大屏）：
  - Mobile：≤ 640px（设计基准，单手操作）
  - Tablet：641–1024px
  - Desktop：≥ 1025px
- **容器宽度**：内容主容器 `max-width: 600px`（解读/对话是阅读场景，窄栏更易读），`padding: 0 16px`（移动）/ `0 24px`（桌面），水平居中。
- **间距梯度（8px 栅格为主，4px 为辅）**：`4 / 8 / 16 / 24 / 32 / 48 / 64`（单位 px）。
- **圆角梯度**：`sm 8px`（小元素）/ `md 12px`（按钮、输入）/ `lg 16px`（卡片、气泡）/ `full 999px`（祈愿按钮、分段控件）。
- **栅格**：单列流式布局（移动优先），桌面端不强行多列——内容型陪伴产品保持单栏阅读节奏；设置页内表单项纵向堆叠。

---

## 6. 动效与交互（L1 静态优雅 — 用户指定默认）

**L1（本项目档位）：**
- 按钮/链接 hover：`transition 200ms ease-out`，色彩 + 轻微 `scale(0.98)` on active
- 卡片 hover：`translateY(-2px)` + 边框色变化，200ms
- 入场：解读/对话内容 `fadeInUp`，持续 400ms，`ease-out`
- **解读流式呈现节奏**（PRD §3.7 要求）：逐字/逐词追加，建议节流到约 **每 30–50ms 一次渲染**（过快无仪式感、过慢显卡顿）；行尾呼吸光标 `blink 1s`。营造"被慢慢读懂"的感受。
- 祈愿反馈：点击后月光晕 `box-shadow` 240ms 渐入，一次性，不循环。

```css
@keyframes fadeInUp { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }
@keyframes blink { 50% { opacity: 0; } }
```

**必备降级（无障碍硬性）：**
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
  /* 流式仍逐字出现，但去掉光标闪烁与入场位移 */
  .reading-stream__cursor { animation: none; }
}
```

> L2/L3 未启用（用户未要求）。如未来要升级，再在此节追加滚动 reveal / 沉浸动效，不要自作主张升级。

---

## 7. Do's & Don'ts

**Do：**
- ✅ 暗色优先，背景用墨蓝中性 `--color-bg` 而非纯黑，减少深夜刺眼
- ✅ 点缀色克制——暖琥珀 `--color-accent` 只用于主动作与强调，大面积留给中性面
- ✅ 解读正文行高 ≥ 1.7（泰语必须），字号 ≥ 16px，保证泪眼/深夜可读
- ✅ 所有可交互元素都有 hover + focus-visible 态，触控目标 ≥ 44px
- ✅ 祈愿用月光青 `--color-blessing`，靠仪式细节体现虔诚，而非俗艳金
- ✅ 危机/错误用柔和 `--color-danger`（非警报红），不制造焦虑

**Don't：**
- ❌ 给 MVP 阶段塞超出 PRD 范围的视觉花活（L2/L3 动效、装饰插画）
- ❌ 用刺眼高饱和金/红当主色——PRD §3.5 明确避免「招财暴富式金光俗艳」
- ❌ 任何亵渎佛教符号的视觉用法（功德/祈愿元素须真诚克制）
- ❌ 硬编码颜色——一律走 `var(--color-*)`
- ❌ 中文/泰语页面只配拉丁字体——必须挂 Noto Sans Thai / Noto Sans SC
- ❌ 在解读/对话场景用催促性视觉（倒计时、跳动红点）——用户处于低谷，不能制造压力

---

## 📎 实现交接（供下游 Claude Code 读取）

```yaml
design_status: ready
theme: 现代克制、暖中带静、深夜一盏灯
interaction_level: L1
color_system: 见第 2 节 CSS 变量（暗色默认 + 亮色降级，零硬编码）
font_system: 见第 3 节（next/font 引入 Noto Sans Thai + Noto Sans SC）
core_components: [Button, Card, Input/Textarea, Nav/Header, ReadingStream, MessageBubble, BlessingAction, AIConfigForm/LanguageSwitcher]
breakpoints: mobile(<=640) / tablet(641-1024) / desktop(>=1025)
motion_libs: []   # L1 纯 CSS，无需动效库
language_default: th   # 泰语默认 + zh 切换
mvp_scope:
  - AI 泰语个性化解读（流式）
  - 可追问的情绪陪伴对话
  - 本地功德/祈愿语境包装（BlessingAction）
evidence_level: yellow
```

---

## 📎 给 Claude Code 的实现指令（MVP 落地）

> 本节是 DESIGN.md 最后一节，衔接"规格"与"实现"。Claude Code 拿到 PRD/ + DESIGN.md 后，**严格按下面规则写代码**。

### 实现纪律（MVP 优先，不可破）

1. **只实现 PRD 中列出的 V1 功能**（3 个：个性化解读 / 陪伴对话 / 功德祈愿）——PRD 的「不做清单」（订阅系统、多玩法、社区、真人占卜师）就是不做，不要"顺手"加。
2. **每个页面先跑通再美化**——HTML 结构 + i18n 文案 + 基础样式 → 跑通 → 再加 L1 动效。
3. **不引入 PRD 技术栈外的依赖**——技术栈见 PRD/02-tech-stack.md（Next.js + Tailwind + Vercel AI SDK + Supabase + next-intl）。L1 不需要任何动效库。
4. **图标用 lucide-react / 内联 SVG**，不要为单个图标装整包。
5. **图片**：本产品几乎无图片需求；若需氛围背景，用纯 CSS 渐变（深墨蓝），不引外部图。
6. **零硬编码颜色**——全部走 `var(--color-...)`，把第 2 节 CSS 变量放进 `src/styles/tokens.css` 并在 globals.css 引入。
7. **所有可交互元素**必须有 hover + focus-visible 态（见第 4 节各组件）。
8. **移动端优先**——先写 ≤640px 样式，再用 `min-width` 加桌面端；触控目标 ≥44px。
9. **不写 README / 测试 / CI 配置**——MVP 阶段都是噪音。
10. **每写完一个页面停下来告诉用户**："X 页已跑通，要不要看一眼？"
11. **安全规则不可砍**（PRD/07 §安全规则）：自伤/绝望信号命中时不出占卜、改显危机支持（泰国热线 1323），用 `--color-danger` 柔和呈现——这是伦理底线，必须实现。
12. **泰语为默认语言**：所有文案走 i18n（th.json 默认 / zh.json），组件内不硬编码字符串；body 行高/字距按第 3 节非拉丁规则。

### 反模式（看到就停下来问）

- 用户说"加个登录页弹窗动画/炫酷过场"但本档位是 L1 → 不要自作主张升级，告诉用户"按 L1 跑完后如要升级再调"。
- 想在解读/对话页加倒计时、跳动红点等催促视觉 → 停下，违反第 7 节 Don't（用户处低谷，不制造压力）。
- 跑通前想"补完整"地加 SEO / Analytics / PWA → MVP 阶段全部缓一缓。
- 想把付费墙做成完整订阅系统 → PRD V1 只要一个轻量付费探针（验证意愿），不是完整订阅，停下来确认。
