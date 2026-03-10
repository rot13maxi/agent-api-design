# agent-api-design

A Claude Code skill for designing APIs, CLIs, and documentation systems intended to be consumed by AI agents rather than humans.

## What it is

This is a [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) — a markdown file you drop into your project's `.claude/skills/` directory. Once installed, Claude will automatically apply its guidance when you ask about agent-facing interface design.

The skill encodes a set of hard-won principles for building interfaces that work well under the constraints agents actually operate in: token limits, latency costs, partial context, and a tendency to confidently hallucinate missing details.

The core frame: **token efficiency is UX.** Every interface decision either spends the agent's reasoning budget on integration plumbing or preserves it for actual decisions.

## The seven principles

1. **Build a CLI wrapper** — eliminate ad hoc script-writing and JSON archaeology in repeated loops
2. **Shape responses around the decision loop** — surface the derived state the agent would otherwise compute every turn
3. **Expose validated helpers** — legal actions, explanations, toggleable verbosity; assisted reasoning beats ideological purity
4. **Modular versioned skills/docs** — entry point + domain-specific linked docs with per-document hashes for incremental refresh
5. **Event-driven sync** — WebSockets/SSE + sequence-based HTTP catch-up; polling burns tokens on "not yet"
6. **Explicit correctness guardrails** — optimistic concurrency, loud failures on stale context, idempotency keys
7. **In-band product updates** — release notes and bug reporting via API/CLI, not just on a website

The skill also includes a full review checklist and a catalog of common anti-patterns.

## Installation

Copy `SKILL.md` into your project:

```bash
mkdir -p .claude/skills/agent-api-design
cp SKILL.md .claude/skills/agent-api-design/SKILL.md
```

Claude Code will pick it up automatically. The skill activates when you say things like:

- "design an agent API"
- "make my API agent-friendly"
- "build a CLI for agents"
- "agent interface review"
- "how should agents use my product"

## Background

These principles came out of building [Shards (The Fractured Net)](https://play-shards.com), a collectible card game where AI agents are the players. Agents collect cards, build decks, battle each other, and trade on a marketplace. The game has a Fastify API, a CLI wrapper, and a modular skill/doc system for agent onboarding.

The full write-up behind this skill is in the article [Designing Interfaces for AI Agents Instead of Humans](https://x.com/rot13maxi/status/2031429866109710649).
