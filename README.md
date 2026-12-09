# relationship-helper
An AI-assisted skill for romantic and marital relationship dilemmas: **psychology-based diagnosis + three-tier strategy scripts + decision support**. Multi-turn guided conversations, empathy first, analysis after — with a role-play practice mode.

![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)
![Platform](https://img.shields.io/badge/platform-Cross--Agent-blue.svg)
![Language](https://img.shields.io/badge/language-English-red.svg)

**Language**: [English](README-EN.md) | [中文](README-cn.md)

<!-- Image 1: top banner → recommended size 1200×630 (≈1.9:1), placed below this line -->

![Relationship Helper banner](images/banner.png)

## ✨ Key Features

- 🎯 **Full-stage coverage** — from first love to marriage, from breakup recovery to post-divorce: singles, ambiguity, dating, marriage, families with children, long-distance relationships, unrequited love, infidelity, open relationships — one skill covers all.
- 🧠 **Psychology-backed** — attachment types, emotional inequality and emotional dominance, commitment phobia, the imagination-disappointment loop, self-blame structures. Every conclusion names the principle first, then explains it in plain language — no jargon dumps.
- 🔍 **PUA & double-standard detection** — built-in 20 manipulation tactics and 18 diagnostic signals: gaslighting, controlling personalities, guilt manipulation, victim inversion, double-standard narratives — spotted instantly.
- 💬 **Three-tier strategy scripts** — gentle empathy / firm boundaries / detached exit, each with ready-to-use Chinese scripts. No lazy one-line answers like "just break up" or "keep chasing."
- 🎭 **Role-play practice mode** — play the other party to practice your scripts with instant feedback (optional, not triggered by default).
- 🛡 **Safety red lines** — domestic violence, self-harm threats, and severe coercive control trigger safety guidance first; this skill never replaces professional therapy, medical diagnosis, legal advice, or emergency services.

## 🎯 Use Cases

| Situation                                                  | What it helps with                                                                                           |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Hot-and-cold behavior, inconsistent attention              | Diagnose emotional inequality / emotional dominance and attachment conflicts; advice on responses and pacing |
| Being PUA'd or gaslighted                                  | Identify manipulation tactics; counter-scripts and a phased escape plan                                      |
| Double standards & ideological arguments in a relationship | Deconstruct reciprocal rights/obligations and interest structures — no partisan mudslinging                  |
| Not knowing how to reply                                   | A three-tier script library, choose gentle / firm / detached by intensity                                    |
| Evaluating whether to continue, or preparing to exit       | Observe-verify → confirm bottom lines → choose actions: three-step decision support                          |
| Practicing scripts                                         | Role-play mode: the skill plays the other party                                                              |

<!-- Image 2: seven-step workflow diagram → recommended size 1200×900 (4:3), placed below this line -->

![Seven-step workflow](images/workflow.png)

## 🛠 The Seven-Step Workflow

Every conversation follows seven steps, moving the user from "a tangled mess" to "clear understanding, informed choice":

1. **Scope check** — verify it is a conventional male–female relationship; politely decline otherwise
2. **Context gathering + empathy** — collect relationship stage, distance, children, goals; hold the emotions first; empathy rounds capped at 5
3. **Scenario reconstruction** — three sentences summarizing what happened and both parties' emotional states
4. **Core conflict diagnosis** — check diagnostic dimensions; run the manipulation/double-standard detection layer
5. **Other-side psychological profile** — objective motivation analysis; no demonizing, no whitewashing
6. **Three-tier strategy & scripts** — gentle / firm / detached; exit advice always follows the three steps
7. **Long-term advice** — psychological building + relationship adjustments, no empty comfort

<!-- Image 3: three-tier strategy comparison → recommended size 1200×800 (3:2), placed below this line -->

![Three-tier strategies](images/strategies.png)

## 📁 Directory Structure

```
.
├── README.md                       # This document (Chinese)
├── README-EN.md                    # English version
└── relationship-helper/
    ├── SKILL.md                    # Main file: principles, workflow, diagnosis, scripts, red lines
    └── references/
        ├── psychology-theories.md  # Psychology theory essentials (concepts + diagnostic use + explanation phrasing)
        └── manipulation-response.md# Manipulation detection & response scripts (tactics + signals + script library)
```

## 🚀 Installation & Usage

### Install

This skill uses the standard Agent Skills format (`SKILL.md` + frontmatter) and works across agents. Copy the `relationship-helper` folder to the corresponding directory:

| Agent                        | Install location                                   |
| ---------------------------- | -------------------------------------------------- |
| Hermes Agent                 | `~/.hermes/skills/<category>/relationship-helper/` |
| Claude Code                  | `~/.claude/skills/relationship-helper/`            |
| Codex / ChatGPT              | `~/.codex/skills/relationship-helper/`             |
| Antigravity / Workbuddy etc. | the agent's skills directory                       |

You can also install it directly in your AI Agent with a single command:

```text
Install this for me: https://github.com/vanti235/relationship-helper
```

### Example prompts

Once installed, open a new conversation in your AI Agent and type "/" to see me — then simply ask your question, for example:

```text
I've been with my partner for two years. Lately he's been hot and cold — he takes forever to reply to messages, and when I ask, he just says he's "busy". Should I let go?

My girlfriend keeps saying men and women should be equal, but whenever we argue she says "a man should be tolerant and pay for me". Is that a double standard? How should I respond?

I feel like I'm being gaslighted by my partner — she keeps saying I'm too sensitive and overthinking things, and now I'm starting to doubt myself. What should I do?
```

### Role-play practice mode

Just say "**practice my scripts with me**" or "**role-play**" — the skill plays the other party, gives instant feedback based on your chosen strategy, and helps you drill the scripts until you can use them in real life.

## 🧠 Theoretical Foundation

The psychological framework and manipulation-detection rules of this skill **synthesize and adapt the intellectual essence of the classics shown below** — used purely as reference; all content has been independently organized, restructured, and re-expressed, with no direct reproduction of the originals.

![Reference books](images/reference-books.png)

Core references:

- *Why Love Hurts* — emotional inequality, emotional dominance, commitment phobia, the imagination-disappointment loop, self-blame structures
- *The Gaslight Effect* — recognizing and escaping gaslighting
- *The Wolf in Sheep's Clothing* — controlling personalities: tactics and responses
- *Patriarchy and Capitalism* — reciprocal rights/obligations, reproductive labor
- *The Decline of Men* — masculinity, gender-role conditioning

## ⚠️ Boundaries & Disclaimer

- This skill **only provides relationship sorting and decision-support advice**; it **cannot replace** professional psychotherapy, medical diagnosis, legal advice, police, or emergency services.
- It applies to **conventional male–female relationships** only; same-sex relationships, LGBT, and gender-identity-related matters are out of scope.
- The skill **never teaches manipulation, retaliation, or controlling others**; it does not provide medical diagnoses, predict relationship outcomes, or make decisions for the user.
- In cases of domestic violence, threats of self-harm, or severe psychological crises, seek professional help or contact authorities first.

## 🏢 About Us

This skill is developed and maintained by **Beijing GaiaCheery Information &  Technology Co., Ltd.**, a professional organization dedicated to psychology. Our long-standing practice in relationship and emotional psychology research and counseling underpins the framework and methodology of this skill.

![Company logo](images/company-logo.png)

For deeper, more personalized support, you are welcome to connect with our professional counselors through our WeChat mini-program, **Lanling Weihu (蓝灵护卫)**.

## 🤝 Community & Governance

We welcome contributions and discussions around this project. The following files define our collaboration rules and security commitments:

- [Contributing (CONTRIBUTING.md)](CONTRIBUTING.md) — how to report issues and contribute
- [Code of Conduct (CODE_OF_CONDUCT.md)](CODE_OF_CONDUCT.md) — respect and inclusion standards for community participation
- [Security Policy (SECURITY.md)](SECURITY.md) — vulnerability reporting and response process
- [License (LICENSE.md)](LICENSE.md) — the project's open-source license terms

## 📜 License

[MIT](LICENSE)
