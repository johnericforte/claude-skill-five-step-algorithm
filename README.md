# claude-skill-five-step-algorithm

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built for Claude](https://img.shields.io/badge/Built%20for-Claude-d97757.svg)](https://claude.com/claude-code)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](.claude-plugin/plugin.json)

> A process audit that questions and deletes before it optimizes and automates, in a fixed order.

By [Eric Forte](https://www.ericforte.com), AI Automation Engineer.

A Claude skill that applies a five-step, order-locked audit to any process, automation, workflow, AI agent, or system: question every requirement, delete, simplify, accelerate, automate. The order is the point. It runs the cheap questions (should this exist?) before the expensive ones (how do we automate it?).

---

## Why this skill exists

Ask a language model to improve a process and it will almost always add to it: a new node, a retry, a wrapper, an agent. Addition feels like progress and reads as helpful. The result is optimized parts that should not exist and automated steps no one questioned.

This skill is a forcing function against that bias. It makes Claude write out a five-step pass in canonical order and refuse to skip ahead, so deletion and questioning come before optimization and automation. It also runs a Backward Check: when you have been adding fixes to the same problem for three rounds, it stops and asks whether the part should exist at all.

The method is documented by Walter Isaacson in _Elon Musk_ (2023), chapter "The Algorithm," and walked through on camera in the Everyday Astronaut Starbase interview (2021). The skill is about the method, not the person, and it refuses to fabricate quotes: every quoted line carries a source and year and traces to `references/sources.md`.

---

## What it does

- Runs the five steps in a fixed order and writes the work out, step by step.
- Refuses to skip steps, including under pressure ("just tell me what to automate").
- Fires a Backward Check when you are iterating on a flawed automation.
- Cites primary sources for every quote, and paraphrases when wording cannot be verified.
- Names the limitations plainly (Chesterton's Fence, safety-critical domains, survivorship).
- Stays tool-agnostic: pure reasoning, no tool calls required.

---

## Install

### Option A: git clone (works today)

```bash
git clone https://github.com/johnericforte/claude-skill-five-step-algorithm.git
claude --plugin-dir claude-skill-five-step-algorithm
```

The skill loads as `five-step-algorithm:audit`.

### Option B: plugin marketplace (pending)

```
/plugin install five-step-algorithm
```

Works in Claude Code. For claude.ai or Claude Desktop, add the skill folder per the current skills install path for that surface.

---

## Quick start

Invoke directly, or just describe a process and let it trigger:

```
/five-step-algorithm:audit
I want to automate client onboarding. Help me design the workflow.
```

It will start at step 1 (question the requirements), not at the automation you asked for.

---

## Use cases

- Deciding whether to automate a manual onboarding or intake process.
- Auditing an n8n, Make.com, or Zapier workflow before extending it.
- Weighing whether to build an AI agent, or whether the task should exist.
- A debugging session where each fix has added complexity and the problem persists.
- A process or SOP review where steps have accreted and no one questions them.
- A system audit before a migration, to avoid carrying dead requirements forward.

---

## FAQ

**Does it only work for automations?** No. It applies to any process: hiring flows, SOPs, AI pipelines, and software, not just no-code automations.

**Will it refuse to help if I just want a quick automation?** It will not skip the questions, but it moves fast. If the process is sound, steps 1 and 2 pass quickly and you reach the automation plan with a cleaner design.

**Is this about Elon Musk?** It is about the method he documented. The skill stays neutral on the person and cites sources for every quote.

**Does it make up Musk quotes?** No. Every quote traces to `references/sources.md` with a verification confidence. Where wording is not verifiable, the skill paraphrases and attributes the paraphrase to itself.

**Why is the order fixed?** Because optimizing or automating a part that should be deleted multiplies the waste. The order spends the cheap questions first.

---

## Contributing

Issues and pull requests welcome. Good first contributions: additional anonymized worked cases, sharper limitation write-ups, and verified source citations.

---

## Author

Built by **Eric Forte**, AI Automation Engineer.

- Website: [ericforte.com](https://www.ericforte.com)
- Blog: [ericforte.com/blog](https://www.ericforte.com/blog)
- LinkedIn: [@johnericforte](https://www.linkedin.com/in/johnericforte/)

---

## License

MIT. See [LICENSE](LICENSE). Method referenced under nominative fair use; see [DISCLAIMER.md](DISCLAIMER.md).
