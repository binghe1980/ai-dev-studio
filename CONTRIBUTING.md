# 贡献指南 · Contributing Guide

[English version below](#english-version)

感谢你愿意为 AI 产品开发工作室贡献!无论是报告 Bug、提出建议、完善文档、还是分享你用这个工作室做出的作品,都非常欢迎。

---

## 🎯 你可以怎样贡献?

### 1. 报告 Bug 或问题

在使用中发现任何不符合预期的行为:

- 先搜索 [Issues](https://github.com/binghe1980/ai-dev-studio/issues) 看看是否已有相同问题
- 如果没有,[新建 Issue](https://github.com/binghe1980/ai-dev-studio/issues/new/choose) 并选择「Bug 报告」模板
- 描述越具体越好:发生在哪个阶段、AI 的具体回复、你期望的回复是什么

### 2. 建议新功能

你有想法让这个工作室更好用?

- 新建 Issue 并选择「功能建议」模板
- 说明这个功能解决什么问题、大概怎么工作、你愿意自己实现还是希望有人来做

### 3. 提问题(小白欢迎)

不确定某个功能怎么用、文档哪里没看懂、或者单纯想讨论?

- 新建 Issue 并选择「提问」模板
- 不要担心问题太「基础」,这个项目就是面向非技术用户的

### 4. 分享你的作品

用这个工作室做出了一个产品?欢迎分享:

- 在 [Discussions](https://github.com/binghe1980/ai-dev-studio/discussions) 里开一个主题
- 附上产品截图、使用心得、遇到的坑
- 我会把优秀案例收集到 README 的「用户案例」板块

### 5. 改进代码或文档

想直接改代码/文档?遵循下面的流程。

---

## 🔧 代码/文档贡献流程

### 准备工作

1. **Fork 本仓库**到你的 GitHub 账号下
2. **克隆你的 Fork** 到本地:
   ```bash
   git clone https://github.com/binghe1980/ai-dev-studio.git
   cd ai-dev-studio
   ```
3. **创建分支**,用清晰的名字描述你的改动:
   ```bash
   git checkout -b fix/typo-in-readme
   # 或
   git checkout -b feature/add-python-cli-template
   ```

### 改动原则

这个项目的核心是**给不懂技术的用户使用**,所以贡献时请遵守:

- ✅ **保持小白友好**:新增的文档、提示、错误信息都用中文 + 日常语言,不说技术术语
- ✅ **保持编号一致**:如果改动涉及文档模板,保持 M/F/P/T 编号体系的一致性
- ✅ **小改动单独提交**:一次 PR 改一件事,不要把多个无关改动混在一起
- ✅ **测试后再提交**:至少在一个真实项目上跑通,确认你的改动没有破坏现有流程
- ❌ **不添加依赖**:这个项目是纯 Markdown 配置,不引入任何 npm 包、Python 库或其他依赖
- ❌ **不添加复杂度**:新功能要权衡「对小白的价值」vs「学习成本」,宁可简单一点

### 提交规范

Git commit 消息建议用这个格式(中英文都可以):

```
<类型>: <简短描述>

<详细说明,可选>
```

类型建议:

- `feat`: 新功能
- `fix`: Bug 修复
- `docs`: 文档改动
- `refactor`: 重构,不改变行为
- `style`: 格式改动(不影响内容)
- `test`: 测试相关

示例:

```
feat: 新增 Python Flask 技术栈参考案例

在 tech-architect/SKILL.md 的参考案例库中增加了 Python Flask + SQLite 
的场景,适合希望用 Python 的小白用户。
```

### 发起 Pull Request

1. Push 你的分支到你的 Fork:
   ```bash
   git push origin fix/typo-in-readme
   ```
2. 在 GitHub 上发起 Pull Request 到本仓库的 `main` 分支
3. PR 描述按照模板填写,说明:
   - 改动了什么
   - 为什么改
   - 是否已经测试过
4. 等待维护者 review

---

## 🎨 文档风格指南

如果你贡献文档或 SKILL.md,请遵循这个项目一贯的风格:

### 语言风格

- **用日常语言,不说技术术语**
  - ❌「使用 OAuth 2.0 协议进行身份认证」
  - ✅「让用户用微信账号登录」

- **多用比喻和生活例子**
  - ❌「API 是应用程序编程接口」
  - ✅「API 就像餐厅的服务员,在厨房和客人之间传菜」

- **给选项而非开放题**
  - ❌「你需要什么数据库?」
  - ✅「你的数据是:A) 只存在用户自己手机上 B) 所有人共享一个云端」

### 格式风格

- 中文标点:使用全角标点(。,:;""()——?!)
- 段落间隔:段落之间空一行
- 代码和命令:保留英文原文,前后加中文说明
- 强调:使用 `**加粗**` 而不是全大写
- 列表:每条不超过 2-3 行,太长就拆分

### 编号风格

保持现有的四层编号体系:

- 需求层:`M001`(模块)、`F001-01`(功能)
- 设计层:`P001`(页面)
- 开发层:`T001`(任务)

新增的文档模板如果涉及这些层级,必须复用现有编号格式,不要发明新的。

---

## 🚀 行为守则

参与贡献时请遵守 [行为守则](CODE_OF_CONDUCT.md)。简单说就是:

- 对人友好,对问题严格
- 不歧视任何人
- 不做与技术讨论无关的攻击
- 小白的问题不嘲笑,认真回答

---

## 📮 联系方式

- GitHub Issues:功能讨论、Bug 报告
- GitHub Discussions:使用交流、作品分享
- 微信公众号:冰河
- 知识星球:冰河的工具屋

---

<a id="english-version"></a>

# Contributing Guide (English)

Thank you for considering contributing to AI Dev Studio! Whether you're reporting bugs, suggesting features, improving docs, or sharing work you've built with this studio—all contributions are welcome.

## How You Can Contribute

### 1. Report Bugs or Issues

- Search existing [Issues](https://github.com/binghe1980/ai-dev-studio/issues) first
- If not found, [create a new Issue](https://github.com/binghe1980/ai-dev-studio/issues/new/choose) using the "Bug Report" template
- Be specific: which stage, AI's actual response, expected response

### 2. Suggest New Features

- Create an Issue with the "Feature Request" template
- Explain the problem it solves, how it works, whether you'll implement it

### 3. Ask Questions (Beginners Welcome)

- Create an Issue with the "Question" template
- Don't worry if questions seem "basic"—this project targets non-technical users

### 4. Share Your Work

- Start a thread in [Discussions](https://github.com/binghe1980/ai-dev-studio/discussions)
- Include screenshots, takeaways, pitfalls
- Outstanding cases will be featured in the README

### 5. Improve Code or Docs

Fork → branch → change → test → pull request. Follow the style guide below.

## Code/Docs Contribution Workflow

### Preparation

1. Fork this repo
2. Clone your fork locally
3. Create a descriptive branch (e.g., `fix/typo-in-readme`, `feature/add-python-cli-template`)

### Change Principles

This project targets non-technical users. When contributing:

- ✅ Keep it beginner-friendly: use plain language, no jargon
- ✅ Keep numbering consistent: preserve M/F/P/T numbering system
- ✅ One change per PR: don't mix unrelated changes
- ✅ Test before submitting: verify on at least one real project
- ❌ No dependencies: this is pure Markdown config, no npm/Python packages
- ❌ No added complexity: weigh "value to beginners" vs "learning cost"

### Commit Format

```
<type>: <short description>

<optional details>
```

Types: `feat`, `fix`, `docs`, `refactor`, `style`, `test`

### Pull Request

1. Push your branch to your fork
2. Open a PR to `main` branch
3. Fill out the PR template
4. Wait for review

## Documentation Style Guide

- **Plain language over jargon**
- **Analogies and real-life examples**
- **Multiple choices over open-ended questions**
- **Preserve four-layer numbering system**: M (module), F (function), P (page), T (task)

## Code of Conduct

All contributors must follow the [Code of Conduct](CODE_OF_CONDUCT.md). In short:

- Be kind to people, strict on problems
- No discrimination
- No personal attacks unrelated to technical discussion
- Don't mock beginners' questions

## Contact

- GitHub Issues: feature discussions, bug reports
- GitHub Discussions: usage exchange, work sharing
