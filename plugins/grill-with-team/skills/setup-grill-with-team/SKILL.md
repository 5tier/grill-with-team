---
name: setup-grill-with-team
description: Set up /grill-with-team in the current repository. Writes docs/agents/grill-sessions.md, adds a Grill sessions section to docs/agents/issue-tracker.md, and adds one pointer line to the repo's agent instructions file (AGENTS.md, CLAUDE.md or .github/copilot-instructions.md). Use once per repository, after installing the grill-with-team skills, or when the user wants to change the tracker, labels or where decisions are recorded.
---

# Set up grill-with-team

Set up the repository so `/grill-with-team` can run. Run once per repository.
Safe to run again: update what exists, never add a second copy.

## Rules

- Show every file change as a diff and **wait for approval** before writing.
- Never create labels, comments or anything else in the tracker without approval.
- Never guess the tracker, its tool, or the mention syntax. Ask, or check by reading.
- If something can't be checked, write it down as "not verified" and tell the user.

## Step 1: Check what's there

Check and report to the user:

1. Are Matt Pocock's `grilling` and `domain-modeling` skills available? `/grill-with-team`
   builds on these two. Check your skill list for them, with or without a plugin prefix
   (for example `mattpocock-skills:grilling`). Don't look for `grill-with-docs`: it can only
   be started by a user, so agents can't see it, even when it is installed.
   If either is missing, tell the user to install Matt Pocock's skills first
   (`npx skills add mattpocock/skills`) and stop.
2. Does `docs/agents/issue-tracker.md` exist? If not, tell the user to run
   `/setup-matt-pocock-skills` first and stop.
3. Where is the glossary? Matt Pocock's skills use `CONTEXT.md` at the repo root, or a
   `CONTEXT-MAP.md` that points to one `CONTEXT.md` per context. Report which one exists.
   If neither exists, that's fine: `domain-modeling` creates `CONTEXT.md` when the first
   term is settled. If the repo has another glossary file (for example `GLOSSARY.md`),
   tell the user and recommend moving its terms into `CONTEXT.md`, so there is one glossary.
4. Does `docs/agents/grill-sessions.md` exist? If yes, this is an update: read it and
   keep the user's earlier choices as defaults.
5. Which agent instructions files does the repo have? The team may use different agents,
   and each reads its own file:

   | Agent | Reads |
   |---|---|
   | Codex | `AGENTS.md` |
   | GitHub Copilot | `AGENTS.md` and `.github/copilot-instructions.md` |
   | OpenCode | `AGENTS.md` |
   | Pi | `AGENTS.md` |
   | Claude Code | `CLAUDE.md` |

   Ask the user which agents the team uses. The pointer line must reach every one of them:
   - If `CLAUDE.md` already imports `AGENTS.md` (a line `@AGENTS.md`), `AGENTS.md` alone is enough.
   - Otherwise add the pointer line to each file the team's agents read.
   - If a needed file doesn't exist, offer to create it. For Claude Code, recommend a
     `CLAUDE.md` that contains only `@AGENTS.md`, so all agents share one file.

## Step 2: Ask the user

Ask one question at a time, each with a recommended answer. Read
`docs/agents/issue-tracker.md` first and suggest answers from it.

1. **Tracker:** which one (YouTrack, Jira, GitHub Issues, GitLab, Azure DevOps, other)?
2. **Tool:** how the agent reaches it (an MCP server or a CLI). Check that the tool is
   available in this session. If it isn't, say so and continue; the user can add it later.
3. **Ticket ID format:** for example `PROJ-123` or `#123`.
4. **Mention syntax:** how to notify a person in a comment, for example `@username`.
5. **Finding a person:** how to look up a username from a name.
6. **Comment format:** Markdown, or something else.
7. **Labels:** names for "waiting", "meeting" and "done". Recommended: `grill-waiting`,
   `grill-meeting` and `grill-done`. On an update, keep the existing names and only ask
   for the ones that are missing.
8. **Decision records:** tickets in the tracker, or ADR files in `docs/adr/`?
   Recommended: whatever the repo already uses. Check for a `docs/adr/` folder.
9. **Reply time:** how long people get to answer a round before it counts toward the
   "two async rounds, then a live meeting" rule. Recommended: 2 working days.
10. **Grill docs:** where the glossary and ADR changes from a grill are committed.
    Ticket comments link to them, so they need to be pushed somewhere the team can see.
    - **Branch per ticket** (recommended): `grill/<ticket-id>` with a pull request, so
      the team reviews glossary and ADR changes. Works with protected branches.
    - **Default branch:** commit and push straight to it. Needs push rights.
    - **Current branch:** commit wherever the working copy is.
    - **Don't commit:** the team handles git. Comments say "not committed yet".
    Check whether the default branch is protected, if the tool can tell, and mention it.

## Step 3: Write the files

Write each file after the user approves its diff.

### 3a. `docs/agents/grill-sessions.md`

Write this template. Replace `<DECISION RECORDS>` with the user's choice:
"decision tickets in the tracker, linked from the ticket" or "ADR files in `docs/adr/`".

~~~markdown
# Grill sessions

Use `/grill-with-team` to grill a ticket as a team, whether everyone is present or not.
Questions the room can't answer stay open on the ticket, and anyone can answer them.
Also use it to check answers: "check answers for <TICKET-ID>".
Use `/grill-with-docs` for a quick grill on your own, with no questions for anyone else.

- Tickets: see `docs/agents/issue-tracker.md` for which tracker this repo uses and how to reach it.
- Glossary: `CONTEXT.md` (Matt Pocock's `domain-modeling` format). Updated during the session, after approval.
- Decision records: <DECISION RECORDS>.

## Topics

Every question is marked with a topic, a hint about what it is about. It never limits
who answers: anyone on the team can answer any question.

| Topic    | About |
|----------|-------|
| Business | Business rules, expected behavior, domain terms |
| Scope    | What's in or out, priority, trade-offs, acceptance criteria |
| Tech     | Technical decisions, design within the repo rules |
| Test     | Test scenarios, test data, edge cases, regressions |

In a grill session:

- For each question the user can answer it, say "leave open", or say "ask <person>".
- "Leave open": the question is posted on the ticket for anyone to answer.
- "Ask <person>": also mention that person in the comment, so they are notified.
  Look up the username in the tracker and confirm it with the user. Anyone can still answer.
- Never guess a username. Never answer for another person. Mention only people the
  user asked by name.

## Tracker rules

- Use the tool named in `docs/agents/issue-tracker.md` for all ticket reads and writes.
- Show every comment, label or field change to the user and wait for approval before writing.
- Labels: exactly one at a time. The "waiting" label while a blocking question is open;
  the "meeting" label while the grill is paused for a live meeting; the "done" label
  when neither applies. "Done" means ready for a spec, not that every question
  is answered: open non-blocking questions are listed in the grill summary.
  The label names are in `docs/agents/issue-tracker.md`.
- Next step after a grill: `/to-spec`, run in the same session, or in a new session after
  the agent has read the ticket and its "Grill summary" comment.
- The ticket is the source of truth. Decisions go on the ticket, in `CONTEXT.md` or in a decision record, never only in chat.
- After every grill session, live or async, post a "Grill summary" comment on the ticket
  in the format from `/grill-with-team`. Show it to the user and wait for approval first.
~~~

If the user asked for other topics (for example UX or Data), add them to the table.

### 3b. Grill sessions section in `docs/agents/issue-tracker.md`

Add this section at the end, filled in with the answers from step 2.
If a "Grill sessions" section already exists, replace it.

~~~markdown
## Grill sessions

Used by `/grill-with-team`.

| Setting | Value |
|---|---|
| Tool | <tool> |
| Ticket ID format | <format> |
| Mention syntax | <syntax> |
| Find a person | <how> |
| Comment format | <format> |
| Waiting label | `<waiting label>` |
| Meeting label | `<meeting label>` |
| Reply time | <reply time, for example 2 working days> |
| Grill docs | <Branch per ticket / Default branch / Current branch / Don't commit> |
| Done label | `<done label>` |

Not verified: <list anything the user couldn't confirm, or "nothing">.
~~~

### 3c. Pointer line in the agent instructions files

Add this line to each file chosen in step 1, if it isn't there already:

~~~markdown
- Before running `/grill-with-docs` or `/grill-with-team`, read `docs/agents/grill-sessions.md`.
~~~

Add nothing else. The grill rules stay in `docs/agents/grill-sessions.md`, so they are
only loaded when someone grills.

## Step 4: Labels in the tracker

Ask whether the three labels exist. If not, offer to create them with the tracker tool.
Create them only after approval. If the tool can't create labels, tell the user to
create them by hand.

## Step 5: Finish

Tell the user:

- which files were created or changed
- what is "not verified"
- how to test before the first real session: post a test comment with a mention on a
  test ticket, check that the person is notified, then add and remove a label
- how to start, for the agents the team uses:
  - GitHub Copilot: `/grill-with-team <TICKET-ID>`
  - Claude Code: `/grill-with-team:grill-with-team <TICKET-ID>` when installed as a plugin,
    or `/grill-with-team <TICKET-ID>` when installed as a plain skill
  - Codex: `$grill-with-team <TICKET-ID>`
  - OpenCode: `@grill-with-team <TICKET-ID>`
  - Pi: `/skill:grill-with-team <TICKET-ID>`

Offer to commit the changed files, so the whole team gets the same setup. Follow the
"Grill docs" choice: with "Branch per ticket", use a branch named `grill/setup` and offer
a pull request, and tell the user to merge it before the first grill: grills read these
settings from the default branch. Stage only the files setup changed, by path. Never switch branches,
stash or discard over uncommitted changes without asking.
