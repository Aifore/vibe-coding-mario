# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库用途

本仓库是公司内部 **AI Coding 分享会**的策划文档库，无源代码。核心产出是：

1. `presentation_script.md` — 分享会主体内容，包含分享大纲、演讲手稿素材、科普内容
2. `super_mario_demo_game_design.md` — 用 AI Coding 开发一款超级马里奥风格小游戏，作为分享会的互动演示载体，替代传统 PPT
3. `company_profile.md` — 公司背景，供生成内容时保持上下文一致

## 公司背景（生成内容时须对齐）

- 约 20 人的娱乐小游戏开发工作室
- **技术栈**：Go（用户端 Web 服务、游戏服务）、Python/Django（运营后台），Redis、MongoDB、Kafka、Kratos、Elasticsearch
- 团队现状：部分成员已深度使用 AI 编程，部分成员仍处于浅度或未使用阶段，分享会目标是推动全员提升 AI 工具使用深度

## 文档编写规范

- 语言：中文，专有名词（模型名、工具名、技术术语）保留英文原文
- Markdown 格式遵循 markdownlint 规则：列表前后须有空行，代码块须标注语言，独立行的粗体文字改用标题（`####`）而非 `**text**`，表格分隔行须加空格（`| --- |`）
- 模型名称以 `presentation_script.md` 主流模型对比表为准：Claude Opus 4.6、Claude Sonnet 4.6、Gemini 3.1 Pro、Gemini 3.0 Flash、GPT-5.3 Codex

## 马里奥游戏设计要点

游戏以关卡/场景承载分享内容，每个场景对应 `presentation_script.md` 的一个主题章节。核心交互方式：

- 顶「?」砖块 → 弹出金币 → 金币放大炸开 → 展示该章节关键概念或模型名称
- `Enter` 键关闭展示，`Space` 键触发下一个金币
- 游戏内展示信息高度压缩（仅标题/关键词），演讲者口头展开讲解
