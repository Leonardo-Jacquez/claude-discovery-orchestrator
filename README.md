# Claude Discovery Orchestrator

A structured system for exploring new ideas when you **don't know what you don't know**.

This repo provides a ready-to-use **Discovery Orchestrator** for Claude Code. It combines:

- Multi-perspective analysis (inspired by Stanford STORM)
- Adversarial assumption challenging
- Iterative synthesis and Unknowns Register

Perfect for early-stage idea refinement, architecture exploration, and surfacing hidden risks before you start building.

## Quick Start

1. Clone this repo
2. Copy the `.claude/` folder into your project (or your global Claude skills location)
3. In Claude Code, run:
   ```
   /discover [your rough idea here]
   ```

The system will run structured discovery cycles until you have clarity or decide to move forward.

## What's Included

- `discovery-multi-perspective` skill
- `discovery-adversarial-challenger` skill
- `discovery-synthesizer` skill
- `/discover` command (the main orchestrator loop)

## How It Works

The orchestrator runs in loops:

1. **Multi-Perspective Scan** — Examines your idea from 6–8 expert viewpoints
2. **Adversarial Challenge** — Actively hunts assumptions, blind spots, and high-impact unknowns
3. **Synthesis** — Produces clear understanding + prioritized Unknowns Register + next steps

You can run multiple cycles to progressively reduce uncertainty.

## Recommended Workflow

- Start broad with `/discover Your idea description`
- Review the Unknowns Register
- Run focused follow-up cycles on the highest-impact questions
- When ready, move to architecture design or implementation

## Customization

You can easily extend the perspectives in `discovery-multi-perspective.md` or make the challenger more aggressive.

## License

MIT License

---

Built for Claude Code. Designed to turn vague ideas into clear, actionable direction.