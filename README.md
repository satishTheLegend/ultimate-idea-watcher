<a name="top"></a>

<div align="center">

<img src="assets/banner.svg" alt="Ultimate Idea Watcher — a Claude Code skill: raw idea to researched, phased, implementation-ready product plan" width="100%" />

<br/><br/>

<!-- Project badges -->
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-6E56CF?style=for-the-badge&logo=anthropic&logoColor=white)](https://docs.claude.com/en/docs/claude-code/skills)
[![License MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-7C3AED?style=for-the-badge&logo=git&logoColor=white)](#-contributing)
[![Maintained](https://img.shields.io/badge/Maintained-yes-9333EA?style=for-the-badge)](#-contributing)

<!-- GitHub social badges (populate once published) -->
[![GitHub Repo stars](https://img.shields.io/github/stars/satishTheLegend/ultimate-idea-watcher?style=flat-square&logo=github&color=FFC83D)](https://github.com/satishTheLegend/ultimate-idea-watcher/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/satishTheLegend/ultimate-idea-watcher?style=flat-square&logo=github&color=238636)](https://github.com/satishTheLegend/ultimate-idea-watcher/network/members)
[![GitHub issues](https://img.shields.io/github/issues/satishTheLegend/ultimate-idea-watcher?style=flat-square&logo=github)](https://github.com/satishTheLegend/ultimate-idea-watcher/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/satishTheLegend/ultimate-idea-watcher?style=flat-square&logo=github)](https://github.com/satishTheLegend/ultimate-idea-watcher/commits)

<br/>

<!-- Action buttons -->
[![Star this repo](https://img.shields.io/badge/⭐%20Star%20this%20repo-FFC83D?style=for-the-badge&logo=github&logoColor=181717)](https://github.com/satishTheLegend/ultimate-idea-watcher/stargazers)
[![Fork](https://img.shields.io/badge/🍴%20Fork-30A14E?style=for-the-badge&logo=github&logoColor=white)](https://github.com/satishTheLegend/ultimate-idea-watcher/fork)
[![Report a bug](https://img.shields.io/badge/🐛%20Report%20a%20bug-D73A49?style=for-the-badge&logo=github&logoColor=white)](https://github.com/satishTheLegend/ultimate-idea-watcher/issues/new)

<br/>

**📦 [Installation](#-installation) · 💡 [Usage](#-usage-examples) · 🚀 [How it works](#-how-it-works) · 🤝 [Contributing](#-contributing)**

</div>

---

> ❝ Drop in a sentence. Get back a researched, dependency-ordered, audit-clean product plan — with ready-to-paste designer and engineering prompts. ❞

> 💜 **If this skill saves you time, please [give it a ⭐](https://github.com/satishTheLegend/ultimate-idea-watcher/stargazers) — it helps other builders discover it!**

## 🎯 Purpose

When you hand Claude Code a raw idea ("I want to build X", "here's my startup idea"), it can write code immediately — but it usually skips the hard parts: validating the problem, finding the missing stakeholders, sequencing work so nothing is built before its foundation, and auditing for the security, privacy, and accessibility gaps that sink real products.

**Ultimate Idea Watcher** closes that gap. It behaves like a coordinated senior product organization — product strategy, design, engineering, security/privacy, and QA — fused into one skill that takes responsibility for the **integrity of your idea across its entire lifecycle**:

```text
Raw Idea → Idea Preservation → Automatic Product Brief → Deep Research
→ Problem Validation → User & Market Analysis → Product Direction
→ Complete Product Architecture → Module & Workflow Architecture
→ Phase Planning → Requirement Traceability
→ Phase N Stage 1 Design → Design Verification & Gap Closure
→ Phase N Stage 2 Implementation Plan → Implementation Verification
→ Next Phase → Cross-Phase Audit → Production-Readiness Audit → Continuous Enhancement
```

You don't fill in a form. You drop in a sentence, rough notes, screenshots, or an existing codebase, and the skill self-initializes the brief, researches what matters, labels every assumption with a confidence rating, and keeps going.

## ✨ What it does

- 🧷 **Preserves your original idea** verbatim while building a structured interpretation alongside it — never silently rewrites your intent.
- 📝 **Auto-fills a product brief** (problem, users, features, business goal, security/privacy, devices, market, constraints) without making you complete it.
- 🔍 **Separates the problem from the proposed solution** so the first idea isn't blindly accepted as the best one.
- 📚 **Runs deep research** with a source-priority model and converts findings into decisions — every major decision records evidence, confidence, alternatives, trade-offs, and the risk if wrong.
- 🏗️ **Defines the complete product** before phasing: users & roles, product objects, modules, features, workflows, state machines, permissions, business model, and MVP boundary.
- 🧱 **Splits work into dependency-safe phases** (auth before protected workflows, canonical data before outputs, payments before paid marketplaces, audit logs before high-impact admin actions, …).
- 🎨 **Generates ready-to-paste prompts** — a **Stage 1 designer prompt** (complete screen inventory, every state, responsive, accessibility, motion/3D with fallbacks, prototype wiring) and a **Stage 2 engineering prompt** (architecture, data, APIs, auth, security, jobs, testing, CI/CD, rollback).
- 🛡️ **Audits continuously**: requirement traceability matrix, gap register with severity, contradiction detection, change-impact analysis, and a production-readiness audit.
- ♿ **Treats security, privacy, and accessibility as defaults**, not add-ons — it raises them before you ask.

## 📋 Metadata

| Field | Value |
|---|---|
| **Skill name** | `ultimate-idea-watcher` |
| **Suggested command** | `/ultimate-idea-watcher` |
| **Type** | Product discovery, research, architecture, planning, design, implementation & verification orchestrator |
| **Operating mode** | Self-initializing, research-driven, adaptive, phase-gated |
| **Default output** | Full Plan |
| **Default design ambition** | XHigh (Max) |
| **Format** | Single self-contained `SKILL.md` |
| **License** | MIT |

> 🆕 Looking for a leaner, modular build with progressive-disclosure reference files and evals? See the companion repo **[ultimate-idea-watcher-v2](https://github.com/satishTheLegend/ultimate-idea-watcher-v2)**.

## 📦 Installation

Claude Code loads skills from `~/.claude/skills/` (personal, available in every project) or `<project>/.claude/skills/` (project-scoped, shareable with your team).

### Option A — Personal skill (recommended)

```bash
git clone https://github.com/satishTheLegend/ultimate-idea-watcher.git \
  ~/.claude/skills/ultimate-idea-watcher
```

### Option B — Project skill

```bash
# from your project root
git clone https://github.com/satishTheLegend/ultimate-idea-watcher.git \
  .claude/skills/ultimate-idea-watcher
```

### Option C — Git submodule (keep it updateable)

```bash
git submodule add https://github.com/satishTheLegend/ultimate-idea-watcher.git \
  .claude/skills/ultimate-idea-watcher
```

After installing, restart Claude Code (or start a new session) so it discovers the skill. Verify with `/skills` or simply describe an idea and watch the skill activate. ✅

## 🚀 How it works

Claude Code reads the `description` in this skill's `SKILL.md` frontmatter and **auto-activates** the skill when your request matches — you don't have to invoke it manually (though `/ultimate-idea-watcher` works too).

It triggers when you:

- 💡 Share a new product, app, SaaS, platform, or marketplace idea — even a single line.
- 🗺️ Ask to plan, scope, research, or validate a product.
- 🧩 Want work split into phases, a full screen inventory, a workflow map, or a design system.
- ✍️ Want design-before-implementation prompts for a designer or an engineer.
- 🔎 Ask to audit a plan for missing requirements, contradictions, or security/privacy/accessibility gaps.
- 🔁 Ask to verify or continue a previously planned product.

## 💡 Usage examples

### Turn a one-liner into a full plan

> "I keep watching my parents struggle to run their small pharmacy — they track expiring medicines and reorders on paper and WhatsApp. Turn this into a real product plan."

→ Preserves the raw idea, auto-fills a brief, researches the domain, separates the pharmacist (operator) from the owner (buyer), auto-includes security/privacy for sensitive data, produces a dependency-ordered phase plan + traceability matrix, and ends with an explicit next action.

### Audit an existing plan for gaps

> "Here's my freelance-invoicing SaaS plan: sign up, create invoices, send to clients, pay via Stripe, dashboard for paid vs unpaid. What am I missing — especially security, privacy, and edge cases?"

→ Surfaces concrete gaps (object-level access / IDOR, Stripe webhook verification, retention/deletion/consent, failed/partial payments, refunds, disputes, voiding invoices), assigns severity, and gives a remediation order — it won't rubber-stamp the plan.

### Get a ready-to-paste designer prompt

> "I'm building a habit-tracking mobile app — streaks, reminders, progress charts. Give me the complete screen list and a designer prompt for phase 1. Mobile-first and accessible."

→ A Stage 1 deliverable: named screen inventory, every state (empty/loading/error/success), explicit accessibility, mobile as a real workflow, motion with reduced-motion fallbacks, prototype wiring with no dead controls.

## 🗂️ Skill structure

```text
ultimate-idea-watcher/
├── SKILL.md      # the complete skill — identity, engines, contracts, rules
├── README.md     # this file
├── LICENSE       # MIT
└── .gitignore
```

This skill is intentionally a **single, self-contained `SKILL.md`** (the full operating manual — idea intake, research, architecture, phasing, Stage 1/Stage 2 contracts, verification, and 65 non-negotiable rules). The modular variant lives in the [`ultimate-idea-watcher-v2`](https://github.com/satishTheLegend/ultimate-idea-watcher-v2) repo.

The `SKILL.md` frontmatter follows the Claude Code skill format:

```yaml
---
name: ultimate-idea-watcher
description: When this skill should be activated (idea → research → architecture → phases → prompts → audit)
---
```

## 🤝 Contributing

Found a gap, want to extend a contract, or improve an engine? Contributions are welcome! 🎉

1. 🍴 Fork the repository.
2. ✏️ Edit `SKILL.md` (keep the frontmatter `name`/`description` intact and accurate — the `description` is what drives auto-activation).
3. 🧪 Keep additions evidence-based, security/privacy/accessibility-aware, and dependency-safe.
4. 🚀 Open a pull request describing the change and its rationale.

## ⭐ Show your support

If **Ultimate Idea Watcher** helped you plan, scope, or ship something, please give it a star — it genuinely helps others discover the project and motivates continued work. 🙏

[![Star this repo](https://img.shields.io/badge/⭐%20Star%20this%20repo-FFC83D?style=for-the-badge&logo=github&logoColor=181717)](https://github.com/satishTheLegend/ultimate-idea-watcher/stargazers)

> 💬 Have an idea or found a bug? [Open an issue](https://github.com/satishTheLegend/ultimate-idea-watcher/issues/new) or [submit a PR](#-contributing).

## 📄 License

Released under the [MIT License](LICENSE) — free to use, modify, and distribute.

---

<div align="center">

**Made with 💜 for the Claude Code community**

⭐ [Star](https://github.com/satishTheLegend/ultimate-idea-watcher/stargazers) · 🍴 [Fork](https://github.com/satishTheLegend/ultimate-idea-watcher/fork) · 🐛 [Issues](https://github.com/satishTheLegend/ultimate-idea-watcher/issues) · 🚀 [v2](https://github.com/satishTheLegend/ultimate-idea-watcher-v2)

[⬆ Back to top](#top)

</div>
