# antigravity-cli-as-tool

Delegate work to Google's `agy` (Antigravity CLI) **as a tool** — Gemini 4 running on your Google AI subscription quota, called headless from any orchestrator (Hermes Agent, Claude Code, another agent, or shell scripts).

## Why "as-tool"

The Antigravity terms permit calling the **unmodified** `agy` CLI as a tool or subagent from another harness. They bar the two things this repo deliberately does not do:

- reusing agy's OAuth credentials or tokens elsewhere,
- repurposing agy as a raw model proxy behind another agent's loop.

So this is a delegation skill: your orchestrator hands self-contained units of work to agy, agy runs them as a complete agent with its own tools, and the orchestrator verifies and integrates the results. Gemini 4 (Neon, Carbon, Hydrogen) runs on your plan's quota with no API bill. agy can also run Claude and GPT models on their own quota pool.

## Install

Hermes Agent:

```bash
hermes skills install ultsaza/antigravity-cli-as-tool
```

Any agent with a skills directory: copy this folder's `SKILL.md` into your skills dir (e.g. `.hermes/skills/`, `.claude/skills/`, `.codex/skills/`).

## Requirements

- `agy` installed: `curl -fsSL https://antigravity.google/cli/install.sh | bash`
- Logged in once, interactively, with a **personal** Google Account (Free, Pro, or Ultra plan). Plan quotas apply to personal accounts only, not Workspace accounts.

See `SKILL.md` for usage, flags, quota discipline, and the rules that keep this on the permitted side of Google's terms.

## License

MIT — see [LICENSE](LICENSE).
