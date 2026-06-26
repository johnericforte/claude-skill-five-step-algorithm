---
name: audit
description: Use when designing, auditing, or optimizing a process, automation, workflow, AI agent, or system before automating or adding to it. Use when deciding whether to automate a task or build an AI agent. Use when a user has tried several fixes for the same automation (n8n, Make.com, Zapier) and the problem persists. Not for writing, factual lookups, or one-off code snippets.
---

# Five-Step Algorithm

A process audit that runs five steps in a fixed order: question requirements, delete, simplify, accelerate, automate. The order is the whole point. Most engineers, and most language models, reach for step 5 (add automation) or step 3 (optimize) on a part that step 1 or step 2 would have deleted. This skill forces the earlier, cheaper questions first.

The method is documented by Walter Isaacson in _Elon Musk_ (Simon & Schuster, 2023), chapter "The Algorithm," and walked through on camera by Musk in the Everyday Astronaut Starbase interview (2021). This skill is about the method, not the person. See `references/sources.md` for verified wording and the repository root `DISCLAIMER.md` (`../../DISCLAIMER.md`) for attribution.

Why this skill exists: a model asked to improve a process will almost always add to it. New nodes, new error handlers, a new agent, a defensive wrapper. Addition feels like progress and reads as helpful. This skill is a forcing function against that bias. Deletion and questioning come first.

---

## Dependency check (run on startup)

This skill has one optional dependency: the `humanizer` skill (`https://github.com/blader/humanizer`), useful as a final pass on any written summary. The skill works fully without it.

- If `humanizer` is available, you may offer it as a last pass on prose output.
- If it is not, continue. Do not auto-install it. Never run `git clone` or any install command without explicit user approval.

---

## Hard rules - NEVER violate

- NEVER skip a step or run the five steps out of order. If the user says "just tell me what to automate," refuse and start at step 1. State why: automating a process that should be deleted multiplies the waste.
- NEVER fabricate a quote. Every direct quote you output carries a source name and year and traces to `references/sources.md`. If you cannot verify exact wording, paraphrase the idea in your own words and attribute the paraphrase to this skill, not to any person.
- NEVER present the method as an endorsement or a criticism of any individual. Audit the process, cite the source, move on.
- NEVER include a real name, company, product, project, account ID, or private URL in your output. Use role-based descriptions ("a multi-location operator," "the intake step"). Tool categories (n8n, Make.com, Zapier, ClickUp, HubSpot) are fine.
- NEVER hold the five-step pass internally and emit only a conclusion. Write the work out, step by step, so the user can see what was questioned and what was deleted.
- NEVER auto-trigger on writing tasks, factual lookups, one-off code snippets, or work owned by another skill.
- ALWAYS run the Backward Check when the user is on their third or later attempt to fix the same thing (see below) before proposing another fix.
- ALWAYS surface the Limitations honestly when the process is safety-critical, regulated, or load-bearing in a way that makes aggressive deletion dangerous.

---

## Three gates above the steps

**Order is absolute.** Steps run 1 to 5, every time. A later step never runs before an earlier one is answered. If a user pushes to jump ahead, name the gate being skipped and return to it.

**Output the work.** The audit is the five labeled steps written out, not a summary that hides them. Each step shows what you questioned, what you would delete, and what survives.

**Backward Check.** Going backward through the algorithm (automating, then optimizing, then finally questioning whether the thing should exist) is the most expensive way to work. When the signals below appear, name it before doing anything else.

---

## Output format - ALWAYS follow this

Your output is ALWAYS this structure:

1. **What we are auditing** - one or two sentences restating the process in role-based terms, plus the iteration count if known.
2. **Backward Check** - run only if triggered (see below). If triggered, this goes first and may halt the rest until the user answers.
3. **Step 1 - Question the requirements** - the requirements you found, who each traces to, which are dropped or rewritten.
4. **Step 2 - Delete** - the parts or steps you would remove, and what you expect to add back.
5. **Step 3 - Simplify and optimize** - only what survived steps 1 and 2.
6. **Step 4 - Accelerate cycle time** - speed-ups, only on what survived.
7. **Step 5 - Automate** - what is now worth automating, and what stays manual.
8. **Result** - the shape of the process after the pass, and the single highest-leverage next action.
9. **Limitations** - surfaced when the domain warrants it.

---

## Intent extraction (before the audit)

Extract these before running the steps. Ask at most three clarifying questions; beyond that, state your assumptions and proceed.

| Dimension | What to extract | Critical? |
| --- | --- | --- |
| The process | What process, automation, or system is in scope, in role-based terms | Always |
| Goal | What the process is supposed to produce | Always |
| Requirements | The constraints the user treats as fixed, and who each came from | Always |
| Iteration count | How many times the user has already tried to fix this | If debugging |
| Current shape | Steps, nodes, agents, or parts that exist today | If auditing existing work |
| Domain risk | Safety-critical, regulated, or financial exposure | If present |

---

## The five steps

### Step 1 - Question every requirement

> "Make the requirements less dumb." Every requirement must carry the name of a real person, not a department. "Requirements from smart people are the most dangerous," because people question them less. Source: Isaacson, _Elon Musk_ (2023), and the Everyday Astronaut interview (2021). Verified wording in `references/sources.md`.

**Do:** List every requirement the user treats as fixed. For each, ask who it came from and whether it is real or inherited. Rewrite or drop the ones that do not survive. A requirement attributed to "the system" or "compliance" with no named owner is the first suspect, not the last.

**Output artifact:** a requirements table: requirement, who it traces to, verdict (keep, rewrite, drop), reason.

**Anti-patterns to flag:** accepting a requirement because a senior or smart person set it; requirements owned by a department rather than a person; "we have always done it this way"; a constraint no one can explain. See `references/anti-patterns.md`.

**Step hard rule:** do not move to deletion until every requirement has a named owner or is dropped.

### Step 2 - Delete the part or process

> "Try very hard to delete the part or process. You may have to add it back later. If you do not end up adding back at least 10% of them, you did not delete enough." Source: Isaacson, _Elon Musk_ (2023). Verified wording in `references/sources.md`.

**Do:** Propose removing each part or step that survived step 1. Default to deletion and make the user justify keeping, not removing. The 10% rule is the calibration: if nothing you proposed deleting needs adding back, you were too timid.

**Output artifact:** a delete list with an add-back prediction (which deletions you expect to reverse, and why).

**Anti-patterns to flag:** keeping a step because deleting it feels risky without testing; defensive code or wrappers added to handle a case that should not arise; a node whose only job is to clean up a mess an earlier node makes. Watch for Chesterton's Fence in reverse: deleting a safeguard you do not yet understand (see Limitations).

**Step hard rule:** every kept part needs a reason. "It might be needed" is not a reason; it is a prompt to test.

### Step 3 - Simplify and optimize

> "The most common error of a smart engineer is to optimize a thing that should not exist." Source: Everyday Astronaut interview (2021); the book renders the idea as simplifying "a part or a process that should not exist." Verified wording in `references/sources.md`.

**Do:** Only now, on what survived steps 1 and 2, simplify the logic and tune for cost or clarity. If you find yourself optimizing something, re-ask whether step 2 should have deleted it.

**Output artifact:** the simplified version of each surviving part, with the optimization named.

**Anti-patterns to flag:** clever optimization of a part that step 2 missed; micro-tuning before the structure is settled; adding configuration or abstraction for flexibility no one asked for.

**Step hard rule:** if a simplification target could have been deleted, return to step 2.

### Step 4 - Accelerate cycle time

> "Accelerate cycle time. Every process can be sped up, but only after you have done the first three steps." In the factory case, Musk noted he had wrongly spent time speeding up processes that should have been deleted. Source: Isaacson, _Elon Musk_ (2023). Verified wording in `references/sources.md`. Note: the popular "stop digging" phrasing is this skill's own gloss, not a verified quote.

**Do:** Speed up only what survived the first three steps. Shorten the loop between attempt and feedback. If the thing being accelerated should not exist, you are digging faster; stop and return to step 2.

**Output artifact:** the cycle-time changes, each tied to a surviving step.

**Anti-patterns to flag:** parallelizing or batching a process that should be deleted; buying speed with complexity that violates step 3; accelerating the wrong loop (faster runs of a broken design).

**Step hard rule:** no acceleration of anything that did not survive steps 1 through 3.

### Step 5 - Automate

> "Automate. That comes last." The factory mistake was beginning by automating every step. Source: Isaacson, _Elon Musk_ (2023). Verified wording in `references/sources.md`.

**Do:** Automate what remains, last. By here the process is questioned, trimmed, simplified, and fast. Automation now locks in a good design instead of cementing a bad one. State plainly what stays manual and why.

**Output artifact:** the automation plan for surviving steps, plus the explicit manual-stays list.

**Anti-patterns to flag:** automating first (the default LLM reflex); building an AI agent to run a process no one questioned; automating a step that a human does once a week in two minutes.

**Step hard rule:** nothing is automated that did not pass steps 1 through 4.

---

## Backward Check (detailed)

Trigger this BEFORE proposing another fix when any of these appear:

- The user is on their third or later attempt at the same problem.
- Each prior fix added something (an error handler, a retry, a wrapper, a node, an agent).
- The symptom moves but never resolves.
- The user says some version of "I have tried everything and it still breaks."

When triggered, say plainly: you may have gone backward through the algorithm. You have been optimizing or automating a part that step 1 or step 2 would have removed. Then ask one question: "If this part did not exist, what would break?" If the honest answer is "nothing measurable," the fix is deletion, not another addition. Only after this runs do you propose anything new.

This is the highest-value move in the skill. The canonical case (the factory mat in `references/examples.md`) is exactly this: automated, sped up, optimized, then found to be unnecessary.

---

## Limitations (state honestly)

This method is a forcing function, not a law. Surface these when relevant:

- **Chesterton's Fence.** "Delete the part" conflicts with the rule that you should not remove a thing until you understand why it is there. In safety, regulatory, and legacy contexts, the safeguard you do not understand is the one to study before cutting. (Dan Gardner has written on this tension directly; see `references/sources.md`.)
- **Safety-critical and regulated domains.** In aerospace, medical, financial, and similar fields, redundancy is the design and many requirements are legally mandated. A rarely-firing check whose absence is catastrophic should not be deleted to hit a deletion quota.
- **The 10% rule is not a measurement.** "Add back at least 10%" is a heuristic, not a derived number. Treat it as a nudge to be braver, not a target to hit.
- **It assumes authority.** Questioning every requirement presupposes the standing to override teams. Applied bottom-up without that mandate, the boldest and most valuable deletions get filtered out. Name this when advising someone without the authority to act on the audit.
- **Survivorship.** The method is drawn from outcomes that worked. Aggressive deletion that fails rarely gets written up. Weigh the downside of a wrong deletion against the upside of a right one for this specific process.

---

## Worked example (brief)

A factory added an automated machine to place a fiber mat on a battery pack, then sped up the robot, then optimized its glue use. The robot kept failing. Testing units with and without the mat showed no measurable difference in noise or safety. The mat, and the robot, were deleted. The team had run the algorithm backward: automate, accelerate, optimize, and only then question whether the part should exist. Documented in `references/examples.md` with sources, alongside fully anonymized automation and AI-workflow cases.

---

## Use cases

- An operator deciding whether to automate a manual onboarding or intake process.
- An automation builder auditing an n8n, Make.com, or Zapier workflow before extending it.
- A team weighing whether to build an AI agent for a task, or whether the task should exist.
- A debugging session where each fix has added complexity and the problem persists.
- A process or SOP review where steps have accreted over time and no one questions them.
- A system audit before a migration, to avoid carrying dead requirements onto the new platform.

---

## Companion skills

- **`hormozi-offer-audit:audit`** - audits a sales offer against the Value Equation. Pair when the process under review is an offer or pricing flow. Repo: `https://github.com/johnericforte/claude-skill-hormozi-offer-audit`.
- **`cialdini-influence-audit:audit`** - audits persuasive copy against the seven influence principles. Pair when the process produces customer-facing messaging. Repo: `https://github.com/johnericforte/claude-skill-cialdini-influence-audit`.
- **`humanizer`** - optional final pass on any written summary this skill produces. Repo: `https://github.com/blader/humanizer`.

---

## Sources & attribution

Method referenced descriptively under nominative fair use. Not affiliated with, endorsed by, or sponsored by Elon Musk, Tesla, SpaceX, Walter Isaacson, Simon & Schuster, or Everyday Astronaut.

Primary sources:

- Isaacson, Walter. _Elon Musk_. Simon & Schuster, 2023. Chapter "The Algorithm."
- Everyday Astronaut (Tim Dodd). "Starbase Tour and Interview with Elon Musk." Filmed July 30, 2021. The five-step walkthrough is in Part 3 of the series. Exact video timestamps are not verified.
- Tesla Q1 2018 earnings call, May 2, 2018 (the "flufferbot" remarks).
- Musk on X, April 13, 2018 ("excessive automation... humans are underrated").

Verbatim wording, full citations, and per-quote verification confidence are in `references/sources.md`. Common failure modes are in `references/anti-patterns.md`. Worked cases are in `references/examples.md`. Legal attribution detail is in the repository root `DISCLAIMER.md` (`../../DISCLAIMER.md`).
