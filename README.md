# AI Ball — football match analysis skill

[![Install](https://img.shields.io/badge/Install-npx_skills_add_aiballfooty%2Faiball--skills-2F8CFF?style=for-the-badge&logo=github&logoColor=white)](#install)
[![Telegram](https://img.shields.io/badge/Telegram-t.me%2Faiballfooty-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/aiballfooty)

> [!TIP]
> **Daily on Telegram → [t.me/aiballfooty](https://t.me/aiballfooty)**: the model's read on each match before kick-off, and how it went after full time.


AI Ball (aiball.samagent.ai) is an AI football match analysis site. For each fixture it shows win/draw/loss probabilities from six models, the data behind them — head-to-head, form, injuries, fixtures — and an AI analyst you can ask where any number comes from.

This repository is an [Agent Skill](https://agentskills.io) that reads AI Ball's open record: the
Balanced-mode reading for every recorded match — the one mode the open record uses — beside the final
score, right or wrong, and how those readings have held up by confidence band, week and competition,
next to simple baselines. The six-model comparison lives on the site's own match pages.

It reads AI Ball's public, read-only JSON endpoints. No account, no API key, nothing to run.

## Install

**One prompt, any agent.** Paste this into Claude Code, Codex, Cursor, OpenClaw, Manus or another
agent. It works out which host it is in, connects AI Ball's remote MCP server with that host's own
config (or falls back to the public REST endpoints), and makes one read-only test call:

```text
Set up AI Ball football data for me by following https://raw.githubusercontent.com/aiballfooty/aiball-skills/main/install-guide.md
```

The guide itself: [install-guide.md](install-guide.md). Host-specific pages:
[Cursor](docs/cursor.md) · [Manus](docs/manus.md).

**Remote MCP server:** `https://aiball.samagent.ai/mcp` (Streamable HTTP). Four tools need no account
(`list_matches`, `get_match_analysis`, `get_match_context`, `get_open_record`); two need an AI Ball
sign-in through OAuth (`get_upcoming_analysis`, `get_my_account`). In Claude Code:

```bash
claude mcp add --transport http --scope user aiball https://aiball.samagent.ai/mcp
```

**Gemini CLI:** this repository is also a Gemini CLI extension (it bundles the same skill):

```bash
gemini extensions install https://github.com/aiballfooty/aiball-skills
```

An AI Ball app is not listed in the ChatGPT app directory yet.

### Install the skill

**Any agent that supports skills** (Claude Code, Codex, Cursor, Gemini CLI, Copilot and others):

```bash
npx skills add aiballfooty/aiball-skills
```

**Claude Code, as a plugin:**

```text
/plugin marketplace add aiballfooty/aiball-skills
/plugin install aiball-football-analysis@aiball
```

**Codex, as a plugin:**

```bash
codex plugin marketplace add aiballfooty/aiball-skills
codex plugin add aiball-football-analysis@aiball
```

**By hand:** copy `skills/aiball-match-analysis/` into your agent's skills folder
(`~/.claude/skills/` for Claude Code, `.agents/skills/` in a project for Codex).

## What to ask

- "What does AI Ball have on today's matches?"
- "How often is aiball.samagent.ai right, and is that better than just taking the favourite?"
- "Show me the Premier League matches it got wrong recently."
- "Which competitions does it cover?"

## What it will and won't do

- Reports all three outcome probabilities together, says when a match is close to even, and puts the
  record next to a favourite-only baseline and a one-in-three baseline.
- Tells you which readings were captured before kick-off by a scheduled job and which were filled in
  from history before the record page launched.
- Readings appear about two hours before kick-off; fixtures further out are not published yet.
- Covers European league and cup football, MLS, Brazilian football, Copa Libertadores and a selection
  of Asian competitions. The Malaysia Super League and Philippine leagues are not covered.
- Does not tell anyone which side to choose and does not discuss money.

## Data and privacy

The skill only sends plain GET requests to `https://aiball.samagent.ai/api/v1/record/…`, or read-only
calls to the MCP server at `https://aiball.samagent.ai/mcp` if you connected it — the same data
shown on the [open record page](https://aiball.samagent.ai/en/record?src=gh). It sends no personal
information. The site's privacy policy: https://aiball.samagent.ai/en/privacy

## Repository contents

This repository contains documentation only: the skill's instructions (`SKILL.md`), an API reference,
the agent installation guide, host setup pages and plugin metadata. AI Ball's models and data stay on its own servers.

## Related

- How the model works, the open-ledger rules, and how to report a data error:
  [aiballfooty/aiball-football-data](https://github.com/aiballfooty/aiball-football-data)

## Contact

https://aiball.samagent.ai/en/contact?src=gh

---

For information only. Not advice. 18+. Documentation licensed under [CC BY 4.0](LICENSE).
