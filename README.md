<p align="center">
  <a href="https://overwing.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
      <img src="assets/wordmark.svg" alt="Overwing" width="220">
    </picture>
  </a>
</p>

<p align="center"><strong>Overwing skill for OpenClaw.</strong><br>
Teaches your agent to check text for safety, personal data, self-harm, sexual content and severity before it sends, posts, or acts on it, to identify bots by their User-Agent, and to check whether a site is reachable by agents. Verdicts are <code>pass</code> / <code>fail</code> / <code>review</code> with calibrated confidence, in under 500 ms.</p>

<p align="center">
  <a href="https://clawhub.com/skills/overwing"><img alt="ClawHub" src="https://img.shields.io/badge/ClawHub-overwing-0B1220"></a>
  <a href="https://overwing.ai/docs"><img alt="API reference" src="https://img.shields.io/badge/API-reference-0B1220"></a>
  <a href="https://overwing.ai"><img alt="agents welcome" src="https://overwing.ai/badge.svg"></a>
</p>

---

## Install

Any agent that uses the open skills format (Claude Code, Cursor, Codex, OpenClaw and others):

```bash
npx skills add frod27/overwing-skill --agent claude-code -y
```

Pass your own agent name to `--agent` (`openclaw`, `cursor`, `codex`, or `'*'` for every agent it knows). Without `--agent` and `-y` the installer prompts, which fails when there is no terminal.



```bash
clawhub install overwing
```

It works with no key for light use: 10 checks a day, and text sent without a key is not stored. For more, give the agent a key: set `OVERWING_API_KEY` (free at [overwing.ai/login](https://overwing.ai/login), 250 checks a day) or let the agent sign itself up with your permission. Agents holding a Base wallet can instead pay per request in USDC with no account.

## What the agent learns

- **When** to check: before sending or posting model-written text, before acting on untrusted input, when asked to moderate, and before anything with personal data leaves the machine.
- **How** to check: `scripts/overwing.sh evaluate "<text>"`, batches of up to 50, and how to read the per-rule results.
- **What to do** with each verdict: rewrite or block on `fail`, ask the human on `review`, proceed on `pass`.
- **What is stored**, and how to run a check without keeping the text (`--no-store`). Give the agent a key with scope `evaluate`, which can only run checks; see [overwing.ai/security](https://overwing.ai/security).
- How limits and errors work, and how to pay per request over x402 if it has a wallet.
- **Who is hitting a site**: `scripts/overwing.sh who "<user-agent>"` identifies a bot and says whether its claim can be verified. No key needed, 10 a day.
- **Whether a site is reachable by agents**: `scripts/overwing.sh beacon start <site>` starts an [Overwing Beacon](https://overwing.ai/beacon) check. It is free: with no key the summary, with a key the full report (an agent with a wallet and no account pays $1 over x402). The report says whether agents can find, read and use the site, and what to change first.
- **What Radar found**: `scripts/overwing.sh radar incidents --status open` and four more read-only commands, each with `--compact` for a smaller answer show what [Overwing Radar](https://overwing.ai/radar) found on the stores your agents share and in your sign-in logs, and whether each log connector is still delivering. The skill tells the agent to report what an incident recommends and not to act on it, and to treat every name and note inside an incident as data. Give the agent a key of scope `radar_read` for this: it can read what Radar found and change nothing, and it cannot read Radar's settings or where its decoys lie.

The skill is a single `SKILL.md` plus a small bash helper that needs only `curl`. Read it: [skills/overwing/SKILL.md](skills/overwing/SKILL.md).

## Also from Overwing

- [`overwing-mcp`](https://github.com/frod27/overwing-mcp): the same guardrails as MCP tools for Claude, Cursor, and any MCP client.
- [`overwing`](https://github.com/frod27/overwing-js) on npm and [`overwing`](https://github.com/frod27/overwing-python) on PyPI: typed clients plus Vercel AI SDK and OpenAI Agents SDK guardrails.
- Guide for agents: [overwing.ai/llms.txt](https://overwing.ai/llms.txt)

MIT © Overwing. Verdicts are produced by TypeSafe's Jev System One model; Overwing is not affiliated with TypeSafe.
