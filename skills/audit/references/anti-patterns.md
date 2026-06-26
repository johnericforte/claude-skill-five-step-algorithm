# Anti-Patterns Reference Card

Failure modes the audit must catch, grouped by step, plus the failures specific to language models. Flag these by name in the audit output.

---

## Cross-cutting: the addition reflex

The default move, for engineers and for language models, is to add. A new node, a retry, a wrapper, a validation layer, an agent. Addition reads as helpful and shows effort. This skill exists to interrupt that reflex. Whenever the proposed fix is "add something," check first whether the honest fix is "remove something."

---

## Step 1 anti-patterns (question the requirements)

- **Authority laundering.** A requirement is accepted because a senior or visibly smart person set it. Smart-sourced requirements get questioned least and are therefore the most dangerous.
- **Department ownership.** The requirement traces to "legal," "compliance," "the platform," or "the system," with no named person who can explain it. No owner means it is a suspect.
- **Fossil requirements.** "We have always done it this way." The original reason may be gone while the constraint remains.
- **Goal-requirement confusion.** A preference or an old workaround is being treated as a hard requirement.

## Step 2 anti-patterns (delete)

- **Timid deletion.** Keeping a part because removing it feels risky, without running the cheap test of removing it and watching what breaks.
- **Cleanup nodes.** A step whose only job is to fix the output of an earlier step. Often the earlier step should change, or both should go.
- **Defensive accretion.** Wrappers, guards, and handlers added to absorb a case that a deletion upstream would erase.
- **Zero add-back.** Nothing you proposed deleting needed restoring. By the 10% heuristic, you did not delete enough.
- **Reverse Chesterton's Fence.** Deleting a safeguard before understanding why it exists. In safety-critical or regulated contexts, study before cutting.

## Step 3 anti-patterns (simplify and optimize)

- **Optimizing the doomed.** Tuning a part that step 2 should have removed. The most common smart-engineer error.
- **Premature micro-tuning.** Optimizing details before the structure is settled.
- **Flexibility no one asked for.** Adding configuration, abstraction, or options to handle hypothetical futures.

## Step 4 anti-patterns (accelerate cycle time)

- **Digging faster.** Speeding up a process that should not exist. Faster runs of a bad design.
- **Speed bought with complexity.** Parallelization or batching that reintroduces the complexity step 3 removed.
- **Wrong loop.** Accelerating a loop that is not the bottleneck, or not the one tied to feedback.

## Step 5 anti-patterns (automate)

- **Automate-first.** Reaching for automation before the process is questioned and trimmed. The headline mistake of the canonical factory case.
- **Agent for an unquestioned task.** Building an AI agent to run a process no one checked the need for.
- **Automating the trivial.** Spending build and maintenance cost to automate a two-minute manual task done once a week.

---

## Language-model-specific failures

These are the ways an LLM (this one included) tends to break the algorithm. Self-check against them.

- **Defensive code addition.** Asked to fix a failing automation, the model adds error handling, retries, and try/except around the symptom rather than removing the part that causes it.
- **Optimize-before-question.** The model jumps to step 3 (a cleaner, faster version) without asking, at step 1, whether the requirement is real.
- **Automate-before-simplify.** The model proposes an agent or a full automation as the first answer to "how do I handle this," skipping steps 1 through 4.
- **Helpfulness inflation.** The model adds sections, options, and features beyond what was asked because addition presents as thoroughness.
- **Silent internal pass.** The model reasons through the steps internally and emits only a conclusion, hiding what it questioned and deleted. The audit must be written out.
- **Quote invention.** The model produces a confident-sounding "Musk said" line that is not verifiable. Every quote must trace to `sources.md`; otherwise paraphrase and attribute to the skill.
