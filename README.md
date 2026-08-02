# mirada-skills

Skills for the [Paperclip](https://github.com/hostinger/hvps-paperclip) agents that staff the **Presales & Demo Lab** department at **Mirada Intelligence Platform**.

Mirada is a retail-intelligence startup for CPG/FMCG brands in LATAM. The Presales & Demo Lab is a 5-agent department whose job is to turn a prospective client's raw video footage into a working computer-vision demo within 24–48 hours. These skills are how the operational agents (Research, Data, Training, Demo) actually do that work.

## Skills

| Skill | Purpose | Primary user |
|---|---|---|
| [`presales-research`](skills/presales-research/SKILL.md) | Company/market research with **Brave Search**, returning a structured research brief. Built for use directly in **Cowork** (chat with Claude) — profile a prospect, scope a vertical, size the pain, map competitors, gather leads. | Anyone doing research in Cowork |
| [`computer-vision-presales`](skills/computer-vision-presales/SKILL.md) | End-to-end CV demo pipeline: brief → dataset sourcing → frame extraction → Roboflow labeling → YOLO11 fine-tune → demo video → executive deck. | Training Agent, Demo Agent |
| [`claude-code-presales`](skills/claude-code-presales/SKILL.md) | Operating the Mirada VPS via Claude Code: Docker, Paperclip plugin install, presales pipeline shell/Python recipes, env management, upgrades. | Data Agent, Training Agent, Demo Agent |

## How agents consume these skills

Hermes / Claude Code agents can install a skill from a public URL pointing to the `SKILL.md` file. Examples:

```
https://raw.githubusercontent.com/<owner>/mirada-skills/main/skills/presales-research/SKILL.md
https://raw.githubusercontent.com/<owner>/mirada-skills/main/skills/computer-vision-presales/SKILL.md
https://raw.githubusercontent.com/<owner>/mirada-skills/main/skills/claude-code-presales/SKILL.md
```

## Context

- **Stack:** Paperclip 2026.512.0 extended with Hermes Agent + Gemini CLI, running behind Traefik on a Hostinger VPS.
- **Models:** operational agents run on OpenRouter free-tier slugs (Hermes auto-detects `OPENROUTER_API_KEY` and has a `:free` fallback chain). Presales Manager runs on `anthropic/claude-sonnet-4.5` via OpenRouter.
- **Privacy:** LFPDPPP (México). No client video may leave the stack; only public/benchmark data goes to Roboflow until the workspace is upgraded to a paid tier that supports private projects.

## License

MIT.
