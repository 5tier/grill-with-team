# grill-with-team

Grill a ticket as a team, whether everyone is in the room or not.

For every question you can answer it, say "leave open", or say "ask <person>".
Questions the room can't answer are posted as a ticket comment, and anyone on the team
can answer them. "Ask <person>" also mentions that person, so they are notified.
Each question has a topic, such as Business or Test, so people can pick the ones they
know. The grill continues when people reply. The glossary and decision records are kept up to date as you go.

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
- To commit grill docs: push access to the repo, and for "Branch per ticket" a way to open
  pull requests (for example `gh` or `glab`).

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

It checks that Matt Pocock's `grilling` and `domain-modeling` skills are installed, then
asks one question at a time, each with a recommended answer:

| Setting | Recommended | What it's for |
|---|---|---|
| Tracker, tool, ticket ID format, mention syntax | read from `docs/agents/issue-tracker.md` | Reading tickets and posting comments |
| Labels | `grill-waiting`, `grill-meeting`, `grill-done` | Where each ticket stands (see below) |
| Decision records | whatever the repo uses, ADRs in `docs/adr/` or decision tickets | Where hard-to-reverse decisions go |
| Reply time | 2 working days | How long people get to answer before a live meeting is suggested |
| Grill docs | Branch per ticket | Where glossary and ADR changes are committed (see below) |
| Agents | the ones your team uses | Which instruction files get the pointer line |

It shows every change before writing, and then:

- writes `docs/agents/grill-sessions.md` (topics and rules)
- adds a "Grill sessions" section with the settings above to `docs/agents/issue-tracker.md`
- adds one pointer line to the instruction files your agents read:
  `AGENTS.md` (Copilot, Codex, OpenCode, Pi), `CLAUDE.md` (Claude Code), or both
- offers to create the three labels in the tracker

The glossary is `CONTEXT.md`, as in Matt Pocock's `domain-modeling`. If the repo has
another glossary file, such as `GLOSSARY.md`, setup offers to move its terms into
`CONTEXT.md`.

The rules are only loaded when someone grills, not in every session.
Setup commits its changes the way "Grill docs" says. With "Branch per ticket" it uses a
`grill/setup` branch and a pull request: merge it before the first grill.
Run setup again at any time to change a setting. It keeps your earlier choices and only
asks about what's missing or what you want to change.

### Labels

A ticket has exactly one of the three labels at a time:

| Label | Means | Who acts |
|---|---|---|
| `grill-waiting` | Blocking questions are posted and waiting for answers | Anyone on the team |
| `grill-meeting` | The grill is paused for a live meeting | Whoever books meetings |
| `grill-done` | No blocking question is open; ready for `/to-spec` | Whoever writes the spec |

`grill-done` doesn't mean every question is answered: open non-blocking questions are
listed in the grill summary.

The grill pauses for a live meeting when two people give conflicting answers, when an
answer changes the scope of the ticket, or when two rounds have each been open for the
reply time with blocking questions still unanswered.

### Grill docs: where the glossary and ADR changes go

Like `domain-modeling`, the grill writes `CONTEXT.md` and ADR files in your working copy.
Ticket comments link to them, so they're committed and pushed when a comment is posted:

| Grill docs | Commits go to |
|---|---|
| Branch per ticket (recommended) | `grill/<ticket-id>` with a pull request, so the team reviews glossary changes |
| Default branch | The default branch, pushed directly (needs push rights) |
| Current branch | Whatever branch you're on |
| Don't commit | Nowhere; comments say "not committed yet" |

You can start a grill from any branch. At the start the grill checks the branch and tells
you what it will do. With "Branch per ticket" it offers to switch to `grill/<ticket-id>`,
or to create it from the default branch, and your uncommitted changes come along. A
later session on the same ticket, such as "check answers", uses the same branch and pull
request. Merge that pull request before `/to-spec`, because `/to-spec` reads `CONTEXT.md`
and the ADRs from your working copy.

The grill only commits the docs files it wrote. It never switches branches, stashes or
discards over your uncommitted work without asking.

## Use

| Agent | Start a session |
|---|---|
| GitHub Copilot | `/grill-with-team PROJ-123` |
| Claude Code (plugin) | `/grill-with-team:grill-with-team PROJ-123` |
| Codex | `$grill-with-team PROJ-123` |
| OpenCode | `@grill-with-team PROJ-123` |
| Pi | `/skill:grill-with-team PROJ-123` |

```text
Here now: Sara and Erik.
```

For each question: answer it, say `leave open`, or say `ask Anna`.
At the end, approve the draft comment. When people have replied:

```text
check answers for PROJ-123
```

### You don't have to keep the session open

Answers can take days, so the grill never depends on the chat. Once the questions are
posted, close the session. Everything the next session needs is on the ticket: the
open questions with their numbers, the questions held back, the label, and the
decisions so far. The glossary and decision records are committed (see "Grill docs").
"Check answers" rebuilds the grill from the ticket. It can run in a new session, by
another team member, with another agent.

- **Before the questions are posted**, answers given in the room exist only in the chat.
  Say yes to checkpoints at the start, and the grill saves them on the ticket after each
  round. If the session ends early, start the grill again on the same ticket and it
  continues from the checkpoint.
- **`/to-spec`** reads the conversation, not the ticket. In a new session, ask the agent
  to read the ticket and its Grill summary first, then run `/to-spec`.

### Example

A shortened session on `PROJ-123 Wishlist` ("a heart icon on each product adds it to
the wishlist"). Sara is in the room; Anna, who knows the business rules, is not.

> **🧑 Sara:** `/grill-with-team PROJ-123`. I'm Sara.
>
> **🤖 Agent:** The glossary defines **Saved Basket** and says *Avoid: wishlist*, so Q1 starts there.
> Git: grill docs go on `grill/PROJ-123`. You're on `feature/payments` with uncommitted work; I won't touch it.
>
> **Q1 [Business, blocking]** Is the Wishlist a new thing, separate from the Saved Basket?
> Recommended: yes. Products are added one at a time, and the basket doesn't change.
> **Q2 [Scope, blocking]** Can products be moved from the Wishlist into the basket? Recommended: not in this ticket.
>
> For each: answer, "leave open", or "ask &lt;person&gt;".
>
> **🧑 Sara:** Q1 agree, call it Wishlist. Q2 agree.
>
> **🤖 Agent:** Proposed for `CONTEXT.md`: **Wishlist**: a Customer's private list of products they might buy later.
> Approve? And should I switch to `grill/PROJ-123` first? Your changes come along, untouched.
>
> **Q3 [Business, blocking]** How does a Customer remove a product from the Wishlist? …
> **Q4 [Test, non-blocking]** Should we test a Wishlist with 500 products? …
>
> **🧑 Sara:** Yes and yes. Q3 ask Anna. Q4 leave open.
>
> **🤖 Agent:** Anna Lind, username `anna.lind`? Here is the draft comment. On approval I commit only
> `CONTEXT.md` to `grill/PROJ-123`, open a pull request, post the comment and add `grill-waiting`.

Posted on the ticket:

> ### Grill questions, async round 1
> Anyone can answer. Reply in this ticket with the question number: "Q3: agree",
> or a correction.
>
> **Q3 [Business, blocking]** How does a Customer remove a product from the Wishlist?
> Asked: @anna.lind
> Recommended: clicking the filled heart again removes it.
> Why: people expect the heart to work both ways.
>
> **Q4 [Test, non-blocking]** Should we test a Wishlist with 500 products?
> Recommended: yes. Why: big lists are where pages get slow.
>
> **Decided so far**
> - Q1: The Wishlist is separate from the Saved Basket. (Sara, in the room)
> - Q2: No moving products into the basket in this ticket. (Sara, in the room)
>
> **Glossary changes** (`CONTEXT.md`, in the pull request)
> - Wishlist: a Customer's private list of products they might buy later.

Anna replies "Q3: agree" on the ticket. Erik, a tester, replies "Q4: yes, and 1,000".
Anyone's reply counts. If two replies disagree, the grill pauses for a live meeting.
Later, in a new session, `check answers for PROJ-123` records both decisions with who
answered, asks any questions that were held back, and posts a **Grill summary**. The label
moves to `grill-done`, and the next step is to merge the pull request and run `/to-spec`.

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
manifests, `.claude-plugin/marketplace.json` and `.github/plugin/marketplace.json`
(the Codex marketplace file has no version).

## Credits

This plugin builds on [Matt Pocock's skills](https://github.com/mattpocock/skills).
The grilling approach, `/grill-with-docs`, the glossary and decision-record conventions
and `/setup-matt-pocock-skills` all come from his work. Thanks, Matt.

## License

[MIT](LICENSE)
