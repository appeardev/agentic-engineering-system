# 🚀 Claude Code Templates — The Agentic Engineering System

> Stop vibe coding. Start agentic engineering.

4 documentation templates that give Claude Code **full context** about your project before writing a single line of code.

Inspired by [Alex Becker's system](https://youtu.be/7DwDddzwoVY?si=O-Hvm4wwVnREJDhd) for building SaaS apps as a non-technical founder.

---

## 📦 What's Inside

```
CLAUDE.md              → Working rules (Claude reads this automatically every session)
docs/PRD.md            → What you're building and why
docs/ARCHITECTURE.md   → How it's technically structured  
docs/BUILD_PLAN.md     → Step-by-step build checklist (6 phases)
```

## ⚡ Quick Start

### New Project

1. Clone this repo into your project:
```bash
git clone https://github.com/appeardev/agentic-engineering-system.git my-project
cd my-project
```

2. Open Claude Code and run:
```bash
claude --plan "Read CLAUDE.md and all docs in /docs/. These are empty templates. Ask me questions to fill them out completely for [YOUR PROJECT NAME]. Start with PRD.md, then ARCHITECTURE.md, then BUILD_PLAN.md, then CLAUDE.md. Ask one section at a time."
```

3. Answer Claude's questions — it fills everything out for you
4. Start building with full context ✅

### Existing Codebase

1. Copy the template files into your repo root
2. Open Claude Code and run:
```bash
claude --plan "Read the existing codebase first, then read CLAUDE.md and all docs in /docs/. These are empty templates. Fill them based on what you find in the code + ask me questions for anything you can't infer. Start with PRD.md, then ARCHITECTURE.md, then BUILD_PLAN.md, then CLAUDE.md."
```

3. Claude reverse-engineers your project and asks what it can't figure out
4. Every future session now has full context 🧠

---

## 🏗️ The 6-Phase Build Process

| Phase | Goal |
|-------|------|
| **1. Project Setup** | Basic structure running locally |
| **2. Core Backend** | API, database, external services |
| **3. Core Frontend** | UI for core functionality |
| **4. Integration** | Connect everything + remaining features |
| **5. Testing & QA** | Bugs, performance, security |
| **6. Deployment** | Go live and monitor |

Each phase has **completion criteria** — you know exactly when to move on.

---

## 🧠 Why This Works

- **CLAUDE.md is read automatically** at every session start — no re-explaining
- **Documentation compounds** — bugs get logged, decisions get tracked
- **6 clear phases** prevent building everything at once
- **Plan first, code second** — Claude asks before it acts
- **Works for technical AND non-technical founders**

---

## 🎯 Key Principles

1. **Plan in chat first** — not in the terminal
2. **Document BEFORE you code** — PRD → Architecture → Build Plan
3. **Segment your code** like floors of a building — less context = better AI performance
4. **Keep it simple** — one terminal + clear process > 8 agents
5. **Update docs after every session** — institutional memory compounds

---

## 📋 The Templates

### CLAUDE.md (Project Root)
Working rules that define Claude's role, your project context, code conventions, and how to handle bugs. Claude reads this file automatically at the start of every session.

### PRD.md (Product Requirements)
Defines what you're building, who it's for, user stories, features (MVP vs nice-to-have), success metrics, and what's explicitly out of scope.

### ARCHITECTURE.md (Technical Design)
Tech stack decisions, project structure, API endpoints, data models, data flows, environment variables, and deployment setup.

### BUILD_PLAN.md (Build Checklist)
Step-by-step build plan broken into 6 phases with tasks, completion criteria, progress logs, and a blockers tracker.

---

## 🔗 Credits

- System inspired by [Alex Becker](https://x.com/ZssBecker) — [Watch the full video](https://youtu.be/7DwDddzwoVY?si=O-Hvm4wwVnREJDhd)
- Templates by [@jorgediazapps](https://x.com/jorgediazapps)

---

## ⭐ Star this repo if it's useful!

And follow [@jorgediazapps](https://x.com/jorgediazapps) for more Claude Code systems and SaaS building content.
