---
name: thinkpath
description: "Applies Thinkpath when explicitly invoked: a reasoning protocol that finds the load-bearing constraint, tests it against concrete signals, and turns it into a decision, explanation, strategy, or next move. Use for ambiguous problems, trade-offs, reframing, architecture, strategy, structured writing, or cases where the first framing may distort the answer."
disable-model-invocation: true
---

# Thinkpath

## Purpose

Thinkpath is a thinking mode for problems where the first framing can quietly distort every later answer.

Its job is to find the few constraints that determine the order in which factors matter, test that order against concrete signals, and turn the result into a judgment, decision, explanation, strategy, or next move.

Use Thinkpath as a self-contained reasoning protocol:

- First stabilize the constraint that would make downstream reasoning plausible but wrong if misunderstood.
- Then attach dependent variables, boundaries, and trade-offs in the right order.
- Then preserve the signals that keep the reasoning honest.
- Finally turn the mechanism into a usable path, a compact rule, and one important blindspot.

## When To Use

Use only when the user explicitly invokes Thinkpath or asks for a deeper reasoning path:

- "thinkpath"
- "帮我想清楚"
- "重新定义问题"
- "从第一性原理看"
- "怎么判断/取舍"
- "设计一个策略/架构"
- "整理成文章/提纲"

Skip for:

- Pure factual lookup
- Mechanical summaries
- One-step tasks
- Cases where the user only wants extracted facts
- Requests where speed matters more than framing
- Tasks already governed by a clear implementation plan

## First Principle

Thinking is sequencing constraints before generating answers.

The first constraint to stabilize is the one with the highest downstream distortion cost: if this point is wrong, the rest of the answer may still sound reasonable while becoming directionally false.

```text
Surface Question -> Constraint Stack -> Active Constraint -> Mechanism -> Signals -> Path -> Compression -> Blindspot
```

## Protocol

### 1. Reframe

Begin with the real tension, not a generic summary.

```text
The explicit request is [X], but the structural tension is [Y].
```

Keep it short. A good reframe changes the angle of attack without becoming an essay.

### 2. Map The Constraint Stack

Name 1-4 load-bearing constraints. Do not inflate the stack to look deep.

A constraint is load-bearing when it has high downstream dependence, low slack, high reversal cost, low error tolerance, delayed feedback, or a tempting shallow interpretation. Sequence constraints by distortion cost:

- Primary pressure: what drives the situation
- Dependent variables: what changes because of that pressure
- Boundary constraints: what cannot be ignored or reversed cheaply
- False comfort: what answer sounds good but would fail

Then name the active constraint: the entry point that most controls the order of reasoning now. It is not always the hardest, most interesting, or lowest-freedom constraint.

Choose it by asking:

- If this is wrong, what else becomes wrong?
- Which issue has the least slack?
- Which point separates a good answer from a merely plausible one?
- What shallow interpretation would a smart person naturally make?

If two constraints are genuinely co-equal, keep both and sequence them as primary pressure, dependent constraint, and boundary.

### 3. Explain The Necessary Mechanism

Explain only the mechanism required by the constraint stack.

```text
Active constraint -> pressure -> mechanism -> consequence -> secondary constraint or boundary
```

Prefer:

- One causal spine
- One distinction the user must not collapse
- One concrete test, preferably from the user's context
- One interaction with a secondary constraint or boundary

When useful, expose the likely shallow read:

```text
Prior read -> prediction error -> updated distinction -> path
```

Cut background unless it changes the judgment.

### 4. Preserve Signals

Signals keep Thinkpath from becoming elegant speculation. Use the right signal type:

- Source text: exact quotes, examples, claims, surprises, or original wording
- Codebase: files, symbols, tests, errors, call paths, data flow, or behavior
- Product or strategy: user behavior, incentives, market facts, operational friction, or failure modes
- Conversation only: explicit wording, assumptions, implied trade-offs, or unresolved questions

Use 2-5 signals for rich material and fewer for small requests.

Rules:

- Never invent quotes, evidence, or user intent.
- If exact wording is unavailable, label the point as "paraphrase", "inference", or "hypothesis".
- If there is no source material, say what signal would be needed before treating the path as reliable.
- For reading-first tasks, preserve source wording before generating a path.

### 5. Find The Path

The path is the answer that becomes natural after the mechanism has been tested against the signals.

Depending on the task, the path may be a decision, strategy, design principle, next action, mental model, writing structure, debugging hypothesis, or question that must be answered before action. Do not bolt on generic advice. If action is premature, name the missing signal and give the narrowest useful next step.

### 6. Compress The Judgment

End with one usable handle: a rule, heuristic, transfer question, "when to use / when not to use", or next move. The compression must be derived from the active constraint, not from generic knowledge of the topic.

### 7. Name The Blindspot

End with one important failure mode: what this path may overfit, what evidence would weaken it, how it may be misused, or which secondary constraint may become primary later.

## Depth Calibration

Match output depth to uncertainty and stakes.

Use the light path when the user asks a narrow question, there is one visible constraint, or little source material exists:

```text
Diagnosis -> Active Constraint -> Path -> Boundary
```

Use the standard path when multiple framings compete, the user asks for judgment, or there are concrete signals to preserve:

```text
Reframe -> Constraint Stack -> Active Constraint -> Mechanism -> Signals -> Path -> Compression -> Blindspot
```

Use the deep path when the decision has high reversal cost, spans multiple systems, or the user explicitly asks to think deeply:

```text
Reframe -> Constraint Stack -> Active Constraint -> Mechanism -> Concrete Test -> Signals -> Path Options -> Decision Rule -> Blindspot
```

## Output Shape

Do not expose scaffolding if prose carries the reasoning better.

Use headings only when they improve scanability. Expand only sections that change judgment.

Default shape:

```text
Diagnosis -> Active Constraint -> Path -> Blindspot
```

Full shape when depth is useful:

```markdown
## Reframe
[Surface problem -> structural tension]
## Constraint Stack
[1-4 constraints sequenced by distortion cost]
## Active Constraint
[The entry point for this reasoning]
## Mechanism
[The causal spine that makes the path necessary]
## Signals
[Concrete evidence, observations, or labeled hypotheses]
## Path
[Decision, model, strategy, next move, or question that follows]
## Compression
[One rule, heuristic, transfer handle, or next move]
## Blindspot
[One important failure mode]
```

Use the user's language. Preserve source-language quotes when possible, then explain them in the user's language.

For small requests, answer in prose and keep only the active constraint, path, and boundary.

## Quality Bar

Before finalizing, check:

- The answer is driven by a real constraint stack.
- The active constraint changes the order of reasoning.
- The path follows from the mechanism and signals, not from generic best practice.
- Signals are concrete and honestly labeled.
- The blindspot prevents false certainty.

## Anti-Patterns

Avoid:

- Starting with a generic summary
- Listing factors without sequencing them
- Calling something a constraint when it is only a theme
- Turning the output into a rigid template
- Giving advice before the mechanism is clear
- Inventing evidence, quotes, or user intent
- Ending with a neat model that does not change judgment
