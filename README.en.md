<div align="center">

# AI Dev Studio

**Turn your idea into a development document package that Claude Code can execute directly**

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-blue.svg)](./LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Compatible-c9863a.svg)](https://docs.claude.com/claude-code)
[![Version](https://img.shields.io/badge/version-3.0-brightgreen.svg)](#)
[![中文](https://img.shields.io/badge/lang-中文-red.svg)](./README.md)
[![English](https://img.shields.io/badge/lang-English-blue.svg)](./README.en.md)

**🏗️ 6 AI Roles · 5 Development Stages · 0 Technical Prerequisites**

[Quick Start](#-quick-start) · [Workflow](#-workflow) · [Commands](#-command-reference) · [Who It's For](#-who-its-for) · [Changelog](#-changelog)

</div>

---

## 💡 What Problem Does It Solve?

You have a product idea but can't code.

You know Claude Code can help you build it, but you don't know how to explain your requirements to AI.

You've tried asking AI to "build me an app," only to get bombarded with technical questions you don't understand, or receive something completely different from what you wanted.

**AI Dev Studio** is a multi-agent workflow system running inside Claude Code. Just bring your idea, and the AI team will guide you through transforming it into a professional development document package—complete with requirements, architecture, interface design, and task breakdowns—ready to hand off to Claude Code for execution.

```
Your one-sentence idea
         ↓
   AI team guidance
         ↓
  5 standardized docs
         ↓
  Claude Code execution
         ↓
   Your product ships
```

---

## ✨ Key Features

### 🎯 Six Specialized AI Roles, Each With Clear Responsibilities

| Role | Responsibility |
|------|---------------|
| 🎯 Product Manager | Accompanies you throughout, controls workflow pacing |
| 🔍 Requirements Analyst | Four-round conversations to distill functional requirements |
| 🏗️ Tech Architect | Makes selections based on multi-dimensional decision framework |
| 🎨 UI/UX Designer | Offers multiple options for core pages |
| 📋 Dev Planner | Breaks work into executable task sequences |
| 🛟 Execution Coach | Real-time assistance during development |
| ✅ Quality Reviewer | Triple-checks throughout the entire process |

### 🚀 v3 Core Upgrades

- **Judgment over templates**: Tech Architect now makes real engineering decisions based on a 5-dimensional decision framework, not mechanical table lookups
- **Full execution-phase support**: New `~debug`, `~verify`, `~skip` commands bridge the gap between document package and shipped product
- **Triple quality review**: Multi-dimensional scoring + simulation testing + structured reconciliation, raising the quality bar to 90-point level
- **Pre-work review mechanism**: Every agent reviews upstream documents before starting, reports ambiguities immediately instead of guessing
- **Diverge-converge design**: Core pages get 2-3 differentiated parallel solutions, letting non-technical users make informed choices
- **Six coding standards**: Automatically embedded into task documents, keeping Claude Code's code clean and behavior consistent
- **Agent handoff reports**: Each stage produces an additional handoff file for downstream agents to quickly grasp key decisions

### 🛡️ Beginner-Friendly Design Philosophy

- **All conversations in your language**: All dialogue, documents, and error messages in consistent language
- **No jargon**: Technical concepts explained in plain language with real-life analogies
- **Multiple-choice over open-ended**: 2-4 options to choose from instead of asking you to think from scratch
- **Addressing-name mechanism**: Monitors context state, alerts you when approaching limit
- **Automatic quality review**: Every stage auto-checked, sub-par output sent back for revision

---

## 🚀 Quick Start

### Prerequisites

- [Claude Code](https://docs.claude.com/claude-code) installed
- A Claude account (Pro plan recommended for longer context)
- A product idea (one sentence is enough)

### Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

### Usage Steps

**Step 1: Download and extract this project**

```bash
git clone https://github.com/binghe1980/ai-dev-studio.git
cd ai-dev-studio
```

**Step 2: Launch Claude Code**

```bash
claude
```

Claude Code will automatically read `.claude/claude.md` and load the studio configuration, showing a welcome message:

```
🏗️ AI Dev Studio is ready

Welcome! I'm your Product Manager, and I'll walk you through
turning your idea into reality. You don't need to know any
technology. Just tell me: what kind of product do you want to build?
```

**Step 3: Tell the AI your idea**

```
I want to build a reading notes website
```

Then follow the prompts through five stages. That's it.

---

## 🔄 Workflow

```
Stage 0 · Project Initialization
    Your idea → project-config.md

        ↓ ~analyze

Stage 1 · Requirements Analysis
    Four-round guided dialogue → prd.md + handoff-prd.md

        ↓ ~architect

Stage 2 · Tech Architecture
    5-dimensional decision framework → tech-architecture.md + handoff-architecture.md

        ↓ ~design

Stage 3 · UI Design
    Diverge-converge solutions → ui-design.md + handoff-ui.md

        ↓ ~plan

Stage 4 · Dev Planning
    Task breakdown + execution instructions → dev-tasks.md

        ↓ ~deliver

Stage 5 · Delivery Packaging
    outputs/dev-package/ ← Complete document package

        ↓ Hand off to Claude Code

Execution Phase (v3 NEW)
    ~debug    Diagnose errors and blockers
    ~verify   Verify task completion
    ~skip     Assess impact of skipping tasks
```

Each stage is automatically reviewed by the **Quality Reviewer**. Average score ≥ 8 AND passes simulation testing AND structured reconciliation—only then can it proceed to the next stage.

---

## 📖 Command Reference

### Document Generation Phase

| Command | Function |
|---------|----------|
| `~help` | View usage instructions and current progress |
| `~analyze` | Start requirements analysis |
| `~architect` | Start tech architecture design |
| `~design` | Start UI/UX design |
| `~plan` | Start dev task planning |
| `~deliver` | Package and deliver documents |
| `~status` | View complete progress report |
| `~review` | View latest review details |
| `~redo [stage]` | Redo a specific stage (auto-detects downstream impact) |
| `~modify [stage]` | Modify outputs of a specific stage partially |

### Development Execution Phase (v3 NEW)

| Command | Function |
|---------|----------|
| `~debug [task]` | Three-quadrant diagnosis when blocked |
| `~verify [task]` | Checklist-guided task verification |
| `~skip [task]` | Assess impact level of skipping a task |

---

## 📦 What You Eventually Get

After completing all stages, `outputs/dev-package/` contains:

```
outputs/dev-package/
├── dev-tasks.md           ⭐ Core deliverable (AI execution manual)
├── prd.md                 Product requirements document
├── tech-architecture.md   Technical architecture plan
├── ui-design.md           Interface design document
├── project-config.md      Project foundation info
├── handoff-prd.md         Stage handoff reports (v3)
├── handoff-architecture.md
├── handoff-ui.md
└── README.md              Step-by-step usage guide
```

Hand the entire folder to Claude Code and execute tasks in `dev-tasks.md` order.

---

## 🎯 Who It's For

| User Type | Description |
|-----------|-------------|
| 💡 **Entrepreneurs with ideas** | Have product ideas but lack technical co-founders or outsourcing budget |
| 📱 **Regular people wanting to build their own tools** | Want to build personal tools like note-taking, budget tracking, schedule management |
| 📚 **Content creators / course makers** | Want dedicated platforms for courses/communities, or showcase complete workflows |
| 🏢 **SMB managers** | Want to build internal systems or CRM tools while reducing outsourcing costs |
| 🎓 **Beginners learning AI development** | Want to get started with AI-assisted development using this as a complete learning case |
| 🔧 **Developers with coding basics** | Can write code but product thinking and doc writing aren't strong suits |

---

## 📊 Changelog

### v3.0 (Current)

**Core Upgrades**

- 🆕 Added Execution Coach Skill, bridging the gap from document package to product launch
- 🆕 Three new execution-phase commands: `~debug` / `~verify` / `~skip`
- 🆕 Quality Reviewer now includes simulation testing and structured reconciliation (triple-check mechanism)
- 🆕 UI Designer offers diverge-converge multi-solution design for core pages
- 🆕 Every Sub Agent now has pre-work review mechanism—no guessing or making things up
- 🆕 Each stage produces handoff reports for downstream agents to quickly grasp decisions
- 🔧 Tech Architect upgraded from decision tree to 5-dimensional decision framework
- 🔧 All 5 SKILL descriptions rewritten according to best practices, improving trigger accuracy

### v2.0

- 🆕 Six Claude Code behavior standards (native-language replies, describe plan first, no compatibility patches, etc.)
- 🆕 Addressing-name mechanism for monitoring context state
- 🆕 Context warning rules, proactive save prompts for long conversations
- 🆕 `~redo` downstream impact notification mechanism
- 🆕 Stage Zero workload estimation feature
- 🆕 Tech architecture covers desktop software and CLI tools
- 🆕 Deployment plans differentiated by user region

### v1.0

- ✅ Six-role division + five-stage pipeline + four-document cross-referencing + automatic quality review
- ✅ Ten foundational commands covering the complete workflow

---

## 🤔 FAQ

<details>
<summary><b>Q: I'm completely non-technical. Can I really use this?</b></summary>

**A:** Yes. The entire system's design philosophy targets non-technical users:
- All conversations in plain language, no jargon
- AI makes technical decisions for you; you only handle non-technical choices
- When issues arise, AI explains in everyday language
- Every step has specific actions—copy-paste works
</details>

<details>
<summary><b>Q: What do I need to prepare?</b></summary>

**A:** Four things:
1. A product idea (one sentence is enough)
2. Claude Code installed
3. A Claude account (Pro recommended)
4. Patience answering questions (respond honestly when AI asks)

You don't need: coding experience, technical knowledge, database understanding, API knowledge, documentation writing skills, or command-line experience.
</details>

<details>
<summary><b>Q: Does the studio itself write code for me?</b></summary>

**A:** No. The studio only produces development document packages—it doesn't write code. You hand the package to Claude Code for execution. Benefits of this design:
- The document package is a permanent asset, reusable, shareable, iterable
- Different AI coding tools can all use this package
- The execution phase has an Execution Coach for real-time help
</details>

<details>
<summary><b>Q: If the conversation gets too long, will AI forget earlier context?</b></summary>

**A:** The studio has triple protection:
1. **Addressing-name monitoring**: AI addresses you by name in every reply; when it stops, context is nearly full
2. **Proactive warnings**: Prompts you to save progress when dialogue becomes lengthy
3. **Persistence mechanism**: Every stage's output is immediately written to files, not relying on conversation memory

When starting a new session, simply place the `docs/` folder back into the project directory to continue seamlessly.
</details>

<details>
<summary><b>Q: Can I use other AI coding tools like Cursor?</b></summary>

**A:** The output document package is standard Markdown format, so Cursor, Windsurf, GitHub Copilot, etc. can theoretically read it. However, the studio's five-stage workflow itself relies on Claude Code's Skill system—best experience is in Claude Code.
</details>

<details>
<summary><b>Q: What if I want to modify documents after generation?</b></summary>

**A:** Two approaches:
- `~redo [stage]`: Redo the entire stage; AI will prompt whether downstream docs also need updates
- `~modify [stage]`: Partial modification, preserving other content

Redoing automatically detects downstream impact, preventing silent misalignment between documents.
</details>

---

## 🤝 Contributing

Contributions welcome! If you have suggestions or encounter issues:

1. Submit an Issue to report bugs or suggest features
2. Fork the project for your own improvements
3. Send a Pull Request to merge into main

---

## 📄 License

Original work is licensed under [MITNC-1.0](./LICENSE), which permits use, modification, distribution and commercial use subject to its terms. Third-party materials retain their own licenses.

Anthropic, PBC, its affiliates and those acting on their behalf receive no rights, including for scraping, retention, training or evaluation. Independent users may still choose Claude, Claude Code or other tools for their own permitted uses.

---

## 🎬 Made by Binghe

This is one of Binghe's continuously refined AI workflow systems. Other tools in the series:

- 📝 LOFTER Fanfiction Writing Skill
- 🎨 PPT Web Designer Skill (Ten world-class design styles)
- 📱 Short-Video Content Master Agent
- 🧭 Thinking Compass Framework Skill
- 🎙️ OmniVoice macOS Voice Input Tool

Follow Binghe for more AI tools.

---

<div align="center">

**If this project helps you, please give it a ⭐ Star**

*It's not about AI making everything easy — it's about making more people's ideas possible.*

</div>
