# thinkpath

An [Agent Skill](https://skills.sh) for constraint-first reasoning — find the load-bearing constraint, test it against concrete signals, and turn it into a decision, explanation, strategy, or next move.

Supports: **Hermes Agent**, **Claude Code**, **Codex**, **Cursor**, and 60+ more via [`npx skills`](https://github.com/vercel-labs/skills).

---

**Thinkpath** 是一个约束驱动的推理协议。它不是给你"更全面"的答案，而是找到那个如果搞错就会让整个推理方向性错误的约束，用具体信号测试它，然后输出判断、决策、策略、解释或下一步行动。

## What it does

Thinkpath is a thinking mode for ambiguous problems where the first framing can quietly distort every later answer:

1. **Reframe** the surface question into the real structural tension
2. **Map the constraint stack** — sequence 1-4 constraints by downstream distortion cost
3. **Identify the active constraint** — the entry point that controls the order of reasoning
4. **Explain the mechanism** — the causal spine that makes the path necessary
5. **Preserve signals** — concrete evidence, observations, or labeled hypotheses
6. **Find the path** — decision, strategy, design principle, or next move
7. **Compress the judgment** — one reusable rule or heuristic
8. **Name the blindspot** — the most important failure mode

## Install

```bash
npx skills add xpinyu/thinkpath-skill
```

Or target specific agents:

```bash
npx skills add xpinyu/thinkpath-skill -a hermes-agent -a claude-code -a cursor
```

## Usage

Invoke Thinkpath explicitly when you need deeper reasoning. The skill activates when you say things like:

- "thinkpath"
- "帮我想清楚"
- "重新定义问题"
- "从第一性原理看"
- "怎么判断/取舍"
- "设计一个策略/架构"
- "整理成文章/提纲"

The agent will guide you through constraint-first reasoning, not generic checklists.

## When to use

- Ambiguous problems with multiple competing framings
- High-stakes trade-offs or architecture decisions
- Strategic thinking, design principles, or mental models
- Structured writing where the argument order matters
- Cases where a smart person's first instinct might be plausible but wrong

## When to skip

- Pure factual lookup
- Mechanical summaries or one-step tasks
- Speed-oriented requests where framing doesn't matter
- Tasks already governed by a clear implementation plan

## Repository Structure

```text
thinkpath-skill/
├── README.md
├── LICENSE
└── skills/
    └── thinkpath/
        └── SKILL.md
```

The skill itself lives in [`skills/thinkpath/SKILL.md`](skills/thinkpath/SKILL.md). That file contains the reasoning protocol the agent executes when invoked.

## Compatibility

The skill follows the cross-platform [Agent Skill](https://skills.sh) pattern: a directory containing a `SKILL.md` file with YAML frontmatter and Markdown instructions. Works with Hermes Agent, Claude Code, Codex, Cursor, Windsurf, Zed, Gemini CLI, and 60+ other agents.

## Author

Created by [pinyu](https://pinyu.ai/).

## License

[MIT](LICENSE)
