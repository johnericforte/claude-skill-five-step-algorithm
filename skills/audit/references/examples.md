# Worked Examples Reference Card

Five cases. One cited public case from manufacturing, one cited public case from software, and three fully anonymized cases in automation and AI work. The anonymized cases use role-based descriptions only and name no person, company, or project.

---

## 1. The factory mat (cited, manufacturing)

**Source:** Tesla Q1 2018 earnings call, May 2, 2018; corroborated across reputable hosts. See `sources.md`.

A car factory needed a fiber mat placed on top of each battery pack, intended to dampen noise. The team built an automated machine to grasp and place the mat, then sped the machine up, then optimized how it applied glue. The machine kept failing; soft fiber is hard for a gripper to handle. The line stalled.

Only then did anyone ask the step-1 question: does the mat need to be there at all? Cars were tested with and without it. No measurable difference in noise or safety. The mat was deleted, and the machine with it.

**Reading:** the team ran the algorithm backward. They automated (step 5), accelerated (step 4), and optimized (step 3) a part that step 1 would have questioned and step 2 would have deleted. This is the canonical Backward Check case.

---

## 2. Burbn to Instagram (cited, software)

**Source:** contemporaneous coverage, TechCrunch, November 8, 2010. See `sources.md`.

A team built a feature-heavy check-in app: check-ins, plans, points, photo posting. Usage data showed people used mainly one feature, photo sharing. Rather than optimize or promote the other features, the team deleted nearly all of them and relaunched the stripped-down app. It grew quickly.

**Reading:** step 1 (question the requirement: do users actually want check-ins and points?) and step 2 (delete the parts) done well, before any optimization or scaling. The photo filters they kept and refined are the roughly 10% added back.

---

## 3. Anonymized: the masking wrapper (automation debugging)

**Setup:** a multi-step automation in a no-code platform kept producing wrong results at one step. A conditional wrapper had been added around that step to handle "empty" cases. Each debugging round added another guard around the wrapper.

**Audit:**
- Backward Check fires: this is attempt four, and every prior fix added a guard. Symptom moves, never resolves.
- Step 1: the requirement "this step must tolerate empty input" traces to no real need; upstream is supposed to guarantee input.
- Step 2: delete the wrapper. The wrapper was masking the real fault, which was an upstream filter passing records it should have dropped. Fix the filter, remove the wrapper and its guards.
- Steps 3 to 5: not needed; the process got simpler, not more automated.

**Reading:** the fix was a step-2 deletion, not a step-3 optimization of the wrapper. Adding logic around a masking part deepens the mask.

---

## 4. Anonymized: 1,349 writes to 2 (workflow optimization)

**Setup:** an automation wrote results to a destination one row at a time inside a loop. A single run made on the order of 1,349 individual write calls and was slow and rate-limited.

**Audit:**
- Step 1: the requirement "write each row as it is processed" came from how the loop was first built, not from a real need for per-row writes.
- Step 2: delete the per-row write inside the loop.
- Step 3: collect the rows into one array and write them in a single bulk operation. The run dropped to two write calls.
- Step 4: with far fewer calls, the cycle time fell on its own; no separate acceleration step was needed.
- Step 5: the now-simple process was safe to leave automated.

**Reading:** the speed-up was a consequence of deletion and simplification, not of adding parallelism or retries. The order produced the result.

---

## 5. Anonymized: the five steps as an AI pipeline (agent design)

**Setup:** a team wanted to add more AI agents to a multi-agent system to improve output quality. The proposed fix was additive: more agents, more review passes.

**Audit:**
- Step 1: question the requirement that more agents improve quality. The named goal was reliable output, not more agents.
- Step 2: delete redundant agents whose work overlapped. Several review agents were checking the same thing.
- Step 3: simplify the surviving pipeline into clear phases (intake, build, review, delivery), one responsibility each.
- Step 4: shorten the loop between a failed output and a corrected one.
- Step 5: automate the trimmed pipeline. The result used fewer agents than the original and produced steadier output.

**Reading:** the instinct (add agents) was the addition reflex. The algorithm forced deletion and structure first; automation came last and locked in a simpler design.

---

All anonymized cases describe role-based patterns only. They name no individual, company, product, project, account, or private URL.
