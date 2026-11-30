# AGENTS.md Templates

[English](#english) · [简体中文](#简体中文)

## English

This repository contains a reusable [`AGENTS.md`](AGENTS.md) template for numbering and naming Codex chats within a project. The template is written in Chinese and uses 杭建智服 as its example project.

### Use the template

1. Copy [`AGENTS.md`](AGENTS.md) to your project root. If the project already has an `AGENTS.md`, add the naming section to the existing file.
2. Replace `杭建智服` with your project name. You can also adapt the example title to your work.
3. Start a new Codex chat in the project. The template tells Codex to assign and verify the chat title before starting the task.

### Chat naming rules

- Use `NN_Chat topic`, with at least two digits and a leading zero for single-digit numbers. Example: `01_Update setup notes`.
- Check all existing and archived chats in the project, including every page of results. Add 1 to the largest numeric title prefix. If there are no numbered chats, start at `01`.
- Keep the original number when continuing an existing chat. Use the exact title if the user specifies one.

## 简体中文

本仓库提供一份可复用的 [`AGENTS.md`](AGENTS.md) 模板，用于在项目内为 Codex 会话统一编号和命名。模板正文为中文，以「杭建智服」为示例项目。

### 使用方法

1. 将 [`AGENTS.md`](AGENTS.md) 复制到项目根目录。若项目已有 `AGENTS.md`，可将会话命名规则加入现有文件。
2. 将「杭建智服」替换为你的项目名称，也可以按实际工作调整示例标题。
3. 在项目中开启一个新的 Codex 会话。模板会要求 Codex 在开始任务前完成命名并核对标题。

### 会话命名规则

- 采用 `编号_会话主题` 格式，编号至少两位，个位数补零，例如 `01_整理技能清单`。
- 查完本项目现有及已归档会话的所有页面，取标题中最大的数字前缀加 1。暂无编号时从 `01` 开始。
- 继续已有会话时沿用原编号。用户明确指定标题时，使用指定的标题。
