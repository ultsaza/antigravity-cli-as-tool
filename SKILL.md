---
name: antigravity-cli-as-tool
description: Delegate work to agy as a tool; Gemini via Google AI plan
license: MIT
compatibility: macos, linux
metadata:
  version: 1.0.0
  author: ultsaza
  source: https://github.com/ultsaza/antigravity-cli-as-tool
  tags: [gemini, antigravity, agy, delegation, subagent]
---

# antigravity-cli-as-tool — delegate work to Google's agy CLI

## Positioning
- Runs Google's Antigravity CLI (`agy`) headless as a **worker agent** called from an orchestrator (Hermes, Claude Code, another agent, or plain shell scripts).
- `agy` stays a complete agent with its own tools (file edits, command execution, web access). The orchestrator delegates self-contained units of work and integrates the results.
- This is **not** a model provider, a raw-model proxy, or a credential-sharing wrapper. Google's Antigravity terms permit calling the unmodified CLI as a tool or subagent from another harness; they bar reusing its credentials or repurposing it as a raw model proxy for an external agent loop. This skill stays on the permitted side of that line.

## Prerequisites
- Install the CLI:
  ```bash
  curl -fsSL https://antigravity.google/cli/install.sh | bash   # binary at ~/.local/bin/agy
  ```
- Log in once, interactively: run `agy` (or any `agy` command) and complete the browser OAuth with a **personal** Google Account (Free, Pro, or Ultra plan). Credentials go to the OS keychain; later runs sign in silently. Plan quotas apply to personal accounts only, not Workspace accounts.
- Check your plan and quota:
  ```bash
  agy usage    # weekly and 5-hour windows, remaining % per model pool
  agy models   # your tier's models (Gemini 4 Carbon visible => Ultra tier)
  ```

## When to use
- Delegate a self-contained unit of coding, review, or research to Gemini 4 on your subscription quota — no API bill.
- Get a second opinion from a different frontier model (agy can also run Claude and GPT models on their own quota pool).
- Batch work where agy writes deliverables to files that the orchestrator then verifies.

## Headless usage (print mode)
```bash
cd <target project dir>                     # agy uses that workspace; outputs land there
agy -p "<self-contained prompt>"            # one non-interactive turn, text output
agy -p "<prompt>" --model gemini-4-carbon-high
agy -p "<prompt>" --output-format json
agy -p "<prompt>" --print-timeout 600s      # default 0 = wait until the turn completes
```
Flags: `--model`, `--effort (low|medium|high|xhigh|max)`, `--mode (accept-edits|auto|plan)`, `--sandbox`, `--add-dir`, `--input-format stream-json` (NDJSON multi-turn), `--json-schema`, `--disable-slash-commands`.
Subcommands: `usage` (quota), `models`, `acp` (ACP stdio server), `conversations`, `mcp`, `plugin`, `changelog`, `update`.

## Rules and pitfalls
1. **Self-contained prompts only**: agy shares none of the caller's session context. Name the files, constraints, and deliverable in the prompt; prefer file-based deliverables for integration.
2. **Workspace trust**: the first run in a new directory may prompt for trust interactively. Do one interactive `agy` run in a directory you plan to delegate to, or run it with the user present.
3. **Permissions**: never `--dangerously-skip-permissions` by default. File reads succeed in print mode; edits and command execution need `--mode accept-edits` or `--mode auto` — verify in a scratch directory first, and ask the user when a delegation needs write or command autonomy.
4. **Quota discipline**: run `agy usage` around large delegations (it prints weekly and 5-hour remaining % for the Gemini pool and the Claude/GPT pool). Report the number when a delegation is large.
5. **Terms boundary**: never read or reuse agy's credentials, never proxy it as a raw model backend for another agent's own loop, never pool accounts. If a use case needs Gemini *as the orchestrator's model*, that is what the Gemini API key / per-user-quota program is for — not this skill.
6. **Long outputs**: `-p` is one turn. Ask agy to write long deliverables to files instead of stdout.
7. **Timeouts**: wrap calls with your runner's timeout and capture the exit code (macOS has no stock `timeout`; use the runner's own).

## Integration pattern
Orchestrator → agy (worker) → files/result → orchestrator verifies and integrates. Delegation prompts should state scope, success criteria, and the output path; the orchestrator checks the result itself before reporting success.
