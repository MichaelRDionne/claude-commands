---
description: Red-team the current request/task/artifact for missing assumptions, failure modes, and guardrails — then do the best lean version without overbuilding.
---

Apply this red-team check to the current request, immediately preceding task context, or the artifact supplied in the arguments below.

Arguments:

```text
$ARGUMENTS
```

## The lean check — always run this

Before answering or acting, identify what the user may be missing:

- risky assumptions
- hidden failure modes
- missing inputs
- needed guardrails or approval gates
- privacy, sensitive-data, credential, browser, file, repo, external-system, or destructive-action risk
- validation or test checks needed
- anything that should become a script, template, skill, slash command, or reusable workflow

Then proceed with the best lean version of the task. Preserve the user's intent, do not overbuild, and make the smallest useful improvement.

If ambiguity is low-risk, make a reasonable assumption and state it. If the action is destructive, privacy-sensitive, external-facing, or could touch the wrong files/accounts/systems, stop and ask first.

## The two-seat roster — when the artifact is worth a real adversary

A single model red-teaming its own work grades its own homework. Two seats with different jobs catch different classes of defect:

| Seat | Good at | Owns |
|---|---|---|
| **Scanner** — a fast, long-context model | breadth, whole-repo and whole-manuscript continuity, syntax and regex verification, speed | finding every place the problem occurs |
| **Judge** — your strongest reasoning tier | state machines, rule precedence, boundary conditions, invariants | deciding which findings are real, and writing the fix |

The scanner owns coverage and the judge owns adjudication. Handing both jobs to one model collapses the check, because the seat that surfaced a candidate is the worst seat to ask whether it matters.

**Announce the roster before you dispatch**, so the reader knows which seats actually ran:

```markdown
[RED TEAM DISPATCH: TWO-SEAT CHECK]
• Target: <artifact name, file path, or task topic>
• Seats: <scanner model> (Scanner) + <judge model> (Judge)
• Transport: <how each seat was reached>
• Protocol: (1) Risky Assumptions, (2) Hidden Invariant Violations, (3) Concrete Drop-In Fix
```

Label the banner with the seats that answered. A banner naming a seat that quietly failed over to something else is the one error nothing downstream can catch, because every later reader takes the attribution at face value.

## Output contract

Every red-team output reports exactly three sections:

1. **Risky assumptions** — fragile or unverified premises, each carrying a severity tag.
2. **Hidden invariant violations and failure modes** — concrete edge cases, rule-precedence collisions, state desync, and statutory or trademark exposure. Same tags.
3. **Concrete drop-in fix** — the exact replacement code, configuration, or text. A theoretical critique with no working replacement does not count as a finding.

### Severity tags replace the item cap

An earlier version of this file capped assumptions at three. That cap was aimed at a real problem. An unbounded list launders low-confidence guesses into the same register as the one real defect. The cap is retired anyway, because it was the wrong instrument for the job. A hard count forces the seat to choose between a fourth genuine P0 and obedience, and the seat obeys.

Tag every item instead:

- `[P0]` — safety, data loss, credential exposure, destructive mutation, unrecoverable state.
- `[P1]` — operational or logic failure: races, unhandled timeouts, parser crashes, schema drift, silent partial failure on realistic input.
- `[P2]` — edge case or contract drift: non-fatal boundaries, leaks under load, brittle coupling.
- `[P3]` — nit.

The tag does the triage the cap was reaching for, and it still works at a finding count of eleven.

**Budget each item to one or two sentences: mechanism, then consequence.** This is the constraint that actually binds, because prose and code compete for the same output tokens. A red team that narrates twelve assumptions at length has nothing left for section 3, which is the only section that fixes anything. Skip the speculative cosmic-ray cases.

### Remediation collisions

Name every case where fixing one finding naively violates another finding's invariant. A review that lists ten independent fixes which cannot all be applied has quietly moved the integration problem to the reader.

### One patch per file

Emit a single unified, syntactically complete replacement block per target file or function. One diff per finding is the failure mode: fragmented diffs collide on line offsets and contradict each other's state assumptions, and the reader finds out at apply time.

Never ship a placeholder where code goes. `// ... rest of code ...` and `# TODO: implement remaining items` turn a review into homework.

Above each block, write one comment line mapping the findings it resolves. That line is what lets a later reader check whether finding six was ever actually fixed.

### Preserve the caller contract

When a downstream executor applies the fix rather than the reviewer:

- `[P0]` and `[P1]` fixes keep existing function signatures, CLI flags, and schema keys, unless the signature is itself the defect.
- A `[P2]` fix that changes an external caller contract ships as an optional backwards-compatible guard.

### When a finding is not yours to close

A finding that turns on a legal, business, or pricing decision is marked `DECISION NEEDED`, with vetted options. Never invent procedural authority for a call you do not have.

## On ensemble size

An earlier version of this fanned every check out to four or five separate model CLIs. That mode is retired, and two seats carry the standard check now.

One lane stays available on demand. For bulk sweeps where priming is the real risk — grading a long manuscript or an exam bank against a key — send an unprimed model the material blind, with no access to the key and no access to the other seats' findings. A blind seat cannot be led, which is the whole reason to spend a third dispatch on one.
