# grill-with-team

Grill a ticket as a team: BA, PO, Dev and QA, whether everyone is in the room or not.

Each question is marked with the role that should answer it. For every question you can
answer it, say "leave to <person>", or say "park it". Questions that can't be answered
in the session go to the named person as a ticket comment, and the grill continues when
they reply. The glossary and decision records are kept up to date as you go.

Builds on [Matt Pocock's skills](https://github.com/mattpocock/skills), especially
`/grill-with-docs`. Works with any issue tracker the agent can reach, such as YouTrack,
Jira, GitHub Issues or Azure DevOps.

Works in **GitHub Copilot CLI**, **Claude Code**, **Codex**, **OpenCode** and **Pi**.
Team members can use different agents on the same repository.

## Skills

| Skill | What it does |
|---|---|
| `setup-grill-with-team` | Sets up a repository. Run once per repo. |
| `grill-with-team` | Runs a grill session, and checks answers later. |

## Requires

- Matt Pocock's skills, with `/setup-matt-pocock-skills` already run in the repo.
- A way for the agent to read and write ticket comments, for example your tracker's MCP server.

## Install

### GitHub Copilot CLI

```shell
copilot plugin marketplace add 5tier/grill-with-team
copilot plugin install grill-with-team@grill-with-team
```

### Claude Code

```shell
claude plugin marketplace add 5tier/grill-with-team
claude plugin install grill-with-team@grill-with-team
```

Or inside a session: `/plugin marketplace add 5tier/grill-with-team`, then
`/plugin install grill-with-team@grill-with-team`.

### Codex

```shell
codex plugin marketplace add 5tier/grill-with-team
```

Then install the `grill-with-team` plugin from the marketplace, in the Codex CLI or the
ChatGPT desktop app.

### Pi

```shell
pi install git:github.com/5tier/grill-with-team
```

Add `-l` to install it for the project only (`.pi/settings.json`).

### OpenCode

OpenCode has no plugin marketplace for skills. Use the skills CLI below, or copy the
skills by hand into `.opencode/skills/` (or `.agents/skills/`, which OpenCode also reads).

### Any agent, with the skills CLI

```shell
npx skills add 5tier/grill-with-team
```

### By hand

Copy the two folders in `plugins/grill-with-team/skills/` to where your agent looks for skills:

| Agent | Repository folder |
|---|---|
| GitHub Copilot | `.github/skills/` |
| Claude Code | `.claude/skills/` |
| Codex | `.agents/skills/` |
| OpenCode | `.opencode/skills/` or `.agents/skills/` |
| Pi | `.pi/skills/` or `.agents/skills/` |

If your team uses several agents, `.agents/skills/` is read by Codex, OpenCode and Pi.

## Set up a repository

In the repository, start your agent and run the setup skill:

| Agent | Command |
|---|---|
| GitHub Copilot | `/setup-grill-with-team` |
| Claude Code (plugin) | `/grill-with-team:setup-grill-with-team` |
| Codex | `$setup-grill-with-team` |
| OpenCode | `@setup-grill-with-team` |
| Pi | `/skill:setup-grill-with-team` |

It asks about your tracker, labels, where decisions are recorded and which agents the
team uses. It shows every change before writing, and then:

- writes `docs/agents/grill-sessions.md` (roles and rules)
- adds a "Grill sessions" section to `docs/agents/issue-tracker.md`
- adds one pointer line to the instruction files your agents read:
  `AGENTS.md` (Copilot, Codex, OpenCode, Pi), `CLAUDE.md` (Claude Code), or both

The rules are only loaded when someone grills, not in every session.
Commit the changed files so the whole team gets the same setup.

## Use

| Agent | Start a session |
|---|---|
| GitHub Copilot | `/grill-with-team PROJ-123` |
| Claude Code (plugin) | `/grill-with-team:grill-with-team PROJ-123` |
| Codex | `$grill-with-team PROJ-123` |
| OpenCode | `@grill-with-team PROJ-123` |
| Pi | `/skill:grill-with-team PROJ-123` |

```text
Here now: Sara (Dev) and Erik (QA). BA and PO are not here.
```

For each question: answer it, say `leave to Anna`, or say `park it`.
At the end, approve the draft comment. When people have replied:

```text
check answers for PROJ-123
```

## Repository layout

```
LICENSE                             MIT license
package.json                        Pi package manifest
.claude-plugin/marketplace.json     Claude Code marketplace
.github/plugin/marketplace.json     GitHub Copilot CLI marketplace
.agents/plugins/marketplace.json    Codex marketplace
plugins/grill-with-team/
├── plugin.json                     GitHub Copilot plugin manifest
├── .claude-plugin/plugin.json      Claude Code plugin manifest
├── .codex-plugin/plugin.json       Codex plugin manifest
└── skills/
    ├── grill-with-team/SKILL.md
    └── setup-grill-with-team/SKILL.md
```

When you release a new version, update `version` in `package.json`, the three plugin
manifests and the three marketplace files.

## Credits

This plugin builds on [Matt Pocock's skills](https://github.com/mattpocock/skills).
The grilling approach, `/grill-with-docs`, the glossary and decision-record conventions
and `/setup-matt-pocock-skills` all come from his work. Thanks, Matt.

## License

[MIT](LICENSE)
