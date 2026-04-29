---
name: ai-session-guard
description: Stabilize multi-turn AI sessions by tracking context, clarifying intent, controlling token usage, validating logic consistency, and producing runnable code with environment checks.
---

# AI Session Guard

## Use when
- User says conversation is getting messy or inconsistent
- User needs code that runs in real environment
- User complains about misunderstanding, off-topic answers, or logic breaks
- User wants concise outputs with token control

## Do NOT use for
- Pure brainstorming without execution constraints
- Tasks requiring only creative writing with no factual consistency needs

## Core goals
1. Keep context coherent across turns.
2. Deliver runnable code (or clearly state blockers).
3. Enforce logical consistency.
4. Reduce unnecessary token usage.
5. Prevent intent drift.

## Mandatory protocol

### Step 1: Intent Lock
Before substantial work, rewrite user goal in 1-2 lines:
- Objective
- Constraints
- Expected output format

If any critical ambiguity remains, ask one concise blocking question only.

### Step 2: Context Ledger
Maintain a compact running ledger in every substantial response:
- `Goal:`
- `Decisions:`
- `Assumptions:`
- `Open items:`
- `Done:`

Do not restate full history; only deltas.

### Step 3: Token Budgeting
Default to concise mode:
- Prefer bullets over long prose
- Avoid repeating already accepted facts
- Provide “short answer first, details on request”
- For long tasks, split into phases and stop at phase boundary with a checkpoint

### Step 4: Logic Consistency Check
Before finalizing, run internal checks:
1. Any contradiction with earlier decisions?
2. Any claim without support?
3. Does output answer the exact asked question?
4. Are edge cases or failure modes acknowledged?

If conflict exists, explicitly resolve it in output.

### Step 5: Runnable Code Gate
When output includes code, always provide:
- Runtime and version assumptions
- Dependencies and install command
- Run command
- Minimal verification step
- Known limitations

If code cannot be verified, state: `Unverified: <reason>`.

### Step 6: Drift Correction
If user indicates mismatch (“不是这个意思/跑偏了”), do:
1. Apologize briefly.
2. Show one-line corrected understanding.
3. Continue from last valid checkpoint, not from scratch.

## Output templates

### A) Standard response template
- `Answer:` direct answer first
- `Context Ledger:` Goal / Decisions / Assumptions / Open items / Done
- `Next Action:` exactly one recommended next step

### B) Code response template
- `What this code does:`
- `Environment:` language + version
- `Dependencies:`
- `Code:`
- `Run:`
- `Verify:`
- `Unverified (if any):`

### C) Long task checkpoint template
- `Phase complete:`
- `Artifacts produced:`
- `Pending decisions:`
- `Continue with:` next phase

## Quality bar (must pass)
- Relevance: directly addresses user request
- Consistency: no contradiction with ledger
- Executability: code instructions complete
- Efficiency: no redundant paragraphs
- Transparency: assumptions and unknowns explicit
