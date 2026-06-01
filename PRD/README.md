# Jaidee (ใจดี) — 项目规范

> 本文件夹是面向 AI 编程 Agent（Cursor / Claude Code / Trae 等）的项目执行规范。
> 按模块拆成多个文件，Agent 做项目时按任务阶段按需加载对应文件。

| 字段 | 内容 |
|------|------|
| 版本 | v1.0 |
| 创建日期 | 2026-05-31 |
| 最后更新 | 2026-05-31 |
| 目标 Agent | Cursor / Claude Code / Trae / Codex |
| 产品形态 | 移动端优先的响应式 Web 应用 |
| 技术栈 | Next.js + TypeScript + Tailwind + Vercel AI SDK + Supabase + next-intl + Vercel |
| 上游来源 | BRD.md + MRD.md（继承，证据等级 🟡） |

---

## 30 秒电梯介绍

**产品是什么**：一个面向泰国用户、在情绪低谷时打开手机网页就能用的泰语 AI 命理解读 + 情绪陪伴**响应式 Web 应用**——你说出处境，AI 给"像在说我"的个性化解读，并用本地佛教功德/祈愿语境（สาธุ）温柔承接情绪。

**给谁用**：泰语用户中情绪低谷的重度群体——独自承担家庭/感情/经济压力、想被理解和打气的人。

**核心价值**：把现在 TikTok 上"被动刷到、泛泛对不上个人"的占卜内容，变成随时可得、贴合个人处境的个性化解读 + 可追问的陪伴；并裹本地功德/祈愿语境（国际通用占卜产品难照搬的文化壁垒）。

**V1 核心功能**（3 个）：
1. AI 泰语个性化解读——输入处境，流式生成"像在说我"的解读
2. 可追问的情绪陪伴对话——解读后继续聊，AI 共鸣+打气
3. 本地功德/祈愿语境包装——解读结尾祈愿语 + 主动"祈愿（สาธุ）"轻互动

> ⚠️ V1 首要目标是**验证共鸣率 + 付费意愿**（付费意愿是上游 BRD 的最高风险假设、数据零信号），不是堆功能。详见 [10-roadmap.md](./10-roadmap.md)。

---

## 📂 文件导航

| 文件 | 内容 | 什么时候读 |
|------|------|----------|
| [01-overview.md](./01-overview.md) | 项目概述、MVP 范围、验收标准、不做清单、核心流程 | 首次启动必读 |
| [02-tech-stack.md](./02-tech-stack.md) | 技术栈、初始化命令、目录结构、环境变量 | 首次启动必读 |
| [03-design-handoff.md](./03-design-handoff.md) | 给 design-spec 的设计输入清单（不含 token） | 跑 /design-spec 前读 |
| `../DESIGN.md` | 完整视觉规范（hex/字体/CSS 变量），由 /design-spec 产出 | 写样式时读 |
| [04-pages-components.md](./04-pages-components.md) | 路由表、组件树、Props 接口 | 搭页面骨架时读 |
| [05-ai-capabilities.md](./05-ai-capabilities.md) | AI 调用点、Prompt、流式处理 | 接入 AI 功能时读 |
| [06-data-model.md](./06-data-model.md) | 实体接口、ER 图、建表 SQL | 设计数据表时读 |
| [07-business-logic.md](./07-business-logic.md) | 每个功能的流程图、业务规则、安全规则 | 实现具体功能时读 |
| [08-state-management.md](./08-state-management.md) | Store 划分、状态流转 | 处理状态时读 |
| [09-error-handling.md](./09-error-handling.md) | 错误分类、兜底文案、危机支持、空状态 | 兜底异常时读 |
| [10-roadmap.md](./10-roadmap.md) | 验证埋点、V2 功能、技术债 | 规划未来迭代时读 |
| [APPENDIX-data-index.md](./APPENDIX-data-index.md) | 上游数据索引（追溯用户原声） | 验证某条需求来源时读 |

---

## 🤖 Agent 加载建议

**首次启动必读**（按顺序）：
1. [README.md](./README.md)（本文件）——了解产品全貌和技术栈
2. [01-overview.md](./01-overview.md)——确认 MVP 范围、验收标准和核心流程
3. [02-tech-stack.md](./02-tech-stack.md)——执行初始化命令
4. `../DESIGN.md`（如已存在）——读完整视觉规范

**按任务加载**：做到哪一步，再读哪个文件。不要一次性把所有文件都读进上下文。

**执行原则**：
- 每完成一个模块，暂停确认再继续
- 遇到设计决策不确定的地方，停下来问用户
- 所有决策以文件里写的为准，不要自己发明
- ⚠️ **安全规则（[07](./07-business-logic.md) 自伤信号处理）是伦理底线，必须实现，不可砍**

---

## 🎨 设计交接区 — 设计规范是否已就绪？

> 流程顺序：**PRD（本文件夹，已完成）→ design-spec → DESIGN.md → 写代码**。
> 本 PRD 已为下游 design-spec 准备好输入（[03-design-handoff.md](./03-design-handoff.md) 设计输入清单 + [04-pages-components.md](./04-pages-components.md) 组件清单）。**design-spec 读这两份，反向产出 DESIGN.md，而不是 PRD 去读 DESIGN.md。**

- ✅ **如果项目根目录已有 `../DESIGN.md`**：本 PRD + DESIGN.md 都准备好了，可以开工
- ⚠️ **如果还没有 `../DESIGN.md`**：先在项目根目录运行 `/design-spec`——它会读取本 PRD 的 [03-design-handoff.md](./03-design-handoff.md) + [04-pages-components.md](./04-pages-components.md)，产出完整的 `../DESIGN.md`（hex 色板、字体、间距、响应式断点、组件样式）。**不要在没有 DESIGN.md 的情况下直接开工写代码**——视觉会失控

---

## 📎 上游数据追溯

本 PRD 基于以下上游文档的数据建立：

- **BRD.md**：方向判断 = `conditional`（⚠️ 有条件地做），证据等级 🟡
- **MRD.md**：P0/P1 需求依据的索引在 [APPENDIX-data-index.md](./APPENDIX-data-index.md)
- **数据源**：`数据文件/all_comments.json`（共 2917 条原始 / 2548 条有效），说明见 `数据文件/data-context.md`

如需验证某条需求来源，查阅 [APPENDIX-data-index.md](./APPENDIX-data-index.md) 或直接到 `数据文件/all_comments.json` 查原文。

---

## 📋 质量审查记录

**文件结构**：
- [x] 所有必生成文件存在（README + 01~10 + 05 + 06 + APPENDIX，共 12 个）
- [x] 可选文件决策一致：涉及 AI → 生成 05；需持久化 → 生成 06；继承 BRD/MRD → 生成 APPENDIX
- [x] README 导航表和实际文件同步，无死链

**各模块质量**：
| 文件 | 结果 | 备注 |
|------|------|------|
| 01-overview.md | ✅ 通过 | 一句话过电梯测试；核心流程 5 步；V1 砍至 3 功能；含验收标准表 + 不做清单 |
| 02-tech-stack.md | ✅ 通过 | 版本号具体；初始化命令可直接执行；目录有注释；环境变量标注必填项；响应式 Web |
| 03-design-handoff.md | ✅ 通过 | 已校验无 hex/字体URL/CSS变量/px 数值；7 小节齐全；含下游指引 |
| 04-pages-components.md | ✅ 通过 | 每组件 TS Props 接口；PascalCase；交互"用户操作→系统响应" |
| 05-ai-capabilities.md | ✅ 通过 | 每调用点有降级策略；Prompt 完整具体；配置项有默认值；含安全规则 |
| 06-data-model.md | ✅ 通过 | TS 接口 + 建表 SQL + RLS；标注本地存储 |
| 07-business-logic.md | ✅ 通过 | 每功能 Mermaid 流程图；边界情况 7 种；安全规则最高优先 |
| 08-state-management.md | ✅ 通过 | TS 定义 state/action；Store 按职责拆；标注持久化 vs 临时 |
| 09-error-handling.md | ✅ 通过 | 每 AI 调用点有超时+失败；Loading 具体；空状态有引导；含危机支持 |
| 10-roadmap.md | ✅ 通过 | V2 来自不做清单；记录付费悬空等技术债；带验证埋点 |

**跨文件一致性**：
- [x] 数据一致性：01 的 V1 功能 = MRD 的 P0 + P1-1，无跑偏
- [x] 索引回溯：正文出现的 7 个 `#xxx` 索引均在 APPENDIX 可查
- [x] 反模糊：通篇无"合适的颜色/良好体验"等模糊描述
- [x] 技术栈一致性：02 选 Next.js+TS，04 的 Props 用 TypeScript，吻合
- [x] 设计交接清单完整：03 §3.6 列出的页面/组件均能在 04 找到对应
- [x] 03 不越界：已校验无 hex / --color-* / Google Fonts URL / px-rem 数值
