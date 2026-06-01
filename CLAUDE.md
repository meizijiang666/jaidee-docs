# CLAUDE.md

本文件指导 Claude Code 在本仓库工作。

## 仓库定位

Jaidee 占卜 App 的**文档工作区**——存放 MRD / BRD / PRD / DESIGN 决策链文档、调研数据与架构预览。
**不是代码仓库**；实现代码在独立的 `jaidee/` 仓库（已被 .gitignore 排除）。

## 目录约定

- 决策链文档：`MRD.md` → `BRD.md` → `PRD/` → `DESIGN.md`，按此顺序产生与阅读，下游继承上游交接区
- 调研数据：`数据文件/`（只读原始数据，勿改），说明见 `data-context.md`
- 预览页：`architecture.html`、`jaidee-preview.html`（纯静态 HTML，可直接打开）
- 文档结论必须挂数据索引（comment_id / video_id），禁止编造数字

## 常用命令

- 预览架构 / 界面：`open architecture.html` / `open jaidee-preview.html`
- 提交改动：跑 `/cc-commit`（一句话中文 message）

## 注意

- 修改 HTML 预览时，只动指定的类/行，避免影响其它区块
- `jaidee/` 与 `claude-project-template/` 不属于本仓库版本管理范围
