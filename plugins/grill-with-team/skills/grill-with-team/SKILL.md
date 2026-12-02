---
name: grill-with-team
description: Run a /grill-with-docs style grill (Matt Pocock's grilling and domain-modeling skills) on a ticket where each question is marked with the role that should answer it. Questions nobody present can answer are posted as a ticket comment to a named person, in whatever issue tracker the repo uses. Also continues the grill when answers come back. Use when BA, PO, Dev and QA grill a ticket together, when someone is missing, when a question should go to someone outside the room, or when the user says "check answers for" a ticket.
---

# Grill with team

A `/grill-with-docs` session for a team. Each question goes to the right person,
whether they are in the room or not.

`/grill-with-docs` is only a wrapper that users start by hand: it can't be called by an
agent. It runs two of Matt Pocock's skills, and this skill builds on those directly:

- **`grilling`:** how to grill (a design tree, asked in rounds).
- **`domain-modeling`:** how to keep the glossary (`CONTEXT.md`) and the decision records.

Load both skills now, with your agent's skill tool. Where this skill and those two
disagree, this skill wins: it adds roles, people, the ticket and approvals.
The ticket is the source of truth. Questions that can't be answered in the
session go to a named person as a ticket comment. Never only through chat history.

Read first:
- `docs/agents/grill-sessions.md`: defines the roles and the rules.
- `CONTEXT.md` at the repo root: the glossary. If there is a `CONTEXT-MAP.md` instead,
  it points to one `CONTEXT.md` per context: use the one that fits the ticket.
- `docs/agents/issue-tracker.md`: which tracker this repo uses (for example YouTrack,
  Jira, GitHub Issues, GitLab or Azure DevOps), how to reach it, how to mention a person,
  and which labels to use.

If `docs/agents/grill-sessions.md` is missing, or the tracker file has no
"Grill sessions" section, stop and tell the user to run `/setup-grill-with-team` first.
If the tracker file doesn't say how to read and write comments, stop and ask the user.
Don't guess the tracker or its commands.

This skill works the same in GitHub Copilot, Claude Code, Codex, OpenCode and Pi.
Where it says `/setup-grill-with-team`, use the way your agent starts a skill:
for example `$setup-grill-with-team` in Codex, `@setup-grill-with-team` in OpenCode,
`/skill:setup-grill-with-team` in Pi, or the plugin name as a prefix in Claude Code.

## Sessions don't have to stay open

Don't expect this session to last. Answers can take days. The user will usually close
the session once the questions are posted, and "check answers" runs later in a new
session, maybe by another person, with another agent. So:

- Put everything a later session needs on the ticket or in the repo: the questions
  comments (with Q-numbers, owners and held-back questions), the label, checkpoints,
  the summary, and the docs committed as "Git" says.
- Never rely on an earlier chat. A new session rebuilds the grill from the ticket's
  comments and label, and the committed docs.
- Until the questions comment is posted, answers exist only in this chat: offer
  checkpoints (see "Checkpoints").

## Words used here

These words mean the same thing in every tracker:

- **Ticket:** the issue, work item or card being grilled.
- **Comment:** a comment on that ticket.
- **Username:** the person's user name in the tracker, used to mention them.
- **Mention:** notifying a person in a comment, using the tracker's syntax.
- **Label:** a tag or label on the ticket. Names come from the tracker file:
  the "waiting" label, the "meeting" label and the "done" label.

## Labels

The ticket has exactly one of the three labels at a time:

- **"waiting":** at least one blocking question is posted on the ticket and not answered
  yet. The people mentioned need to reply.
- **"meeting":** the grill is paused for a live meeting (see "Stop and recommend a live
  meeting"). Someone needs to book the meeting. Not ready for a spec.
- **"done":** no blocking question is open, so the ticket is ready for a spec.
  It does **not** mean every question is answered: non-blocking questions can still be
  open. They are listed under "Open" in the grill summary, with an owner.

Open non-blocking questions stay on this ticket as comments. Don't create a new ticket
for them. Only an answer that changes the scope can lead to a new ticket, and that is
decided in a live meeting (see "Stop and recommend a live meeting").

Set the labels after every post: add the one that applies and remove the others.
A round with only non-blocking questions on a "done" ticket keeps "done".
If the tracker file names no "meeting" label (a repo set up before it existed), use
"waiting" instead and tell the user to run `/setup-grill-with-team` again to add it.

## Question numbers

Number questions Q1, Q2, … per ticket, not per session. Every line in a ticket comment
that is about a question starts with its number, also in "Decided" and "Open" lists,
so the numbers can always be read back from the ticket. When grilling a ticket again,
continue from the highest number in its earlier grill comments. Never reuse a number.

## Every question has a suggested role

Mark each question with the role that should answer it: **BA**, **PO**, **Dev** or **QA**
(see the role table in `docs/agents/grill-sessions.md`). If you're unsure, pick the best fit and say why.
The role is only a suggestion. The user decides who answers.

Ask in the session like this. A round can hold several questions; end the round
with the options once:

> **Q3 [BA, blocking]** Should a failed save keep the entered values?
> Recommended: yes, keep them. Why: the user shouldn't have to type them again.
>
> **Q4 [QA, non-blocking]** Should we test a save that fails twice in a row?
> Recommended: yes. Why: that is when people lose patience and retype.
>
> For each: answer, "leave to <person>", or "park it".

## Use plain language

Questions are read by BA, PO and QA, often on the ticket, without the session around them.
Write every question, recommendation and comment so they can answer without asking back.

- Short sentences. One question per item. Ask about one thing at a time.
- Everyday words. Describe what the user sees or does, not how the code works.
  Write "Should the form keep what the user typed after a failed save?",
  not "Should the form state persist on a 4xx from the save endpoint?"
- No code names, class names, table names or file paths in BA, PO and QA questions.
  Technical detail is fine in Dev questions.
- Use the terms from `CONTEXT.md`. If a term is new or unclear, explain it in a few words.
- Make the recommendation a clear choice: "Yes, keep them." or "No, clear the form."
- Keep "Why" to one short line that a non-developer understands.
- If a question needs background, add one sentence of context before it. No more.
- Read each question once more before showing it: could the person answer it
  without opening the code or asking you? If not, rewrite it.

## Keep the docs up to date

Follow `domain-modeling` for the docs, during the session, not only at the end.
One difference: `domain-modeling` writes changes right away. Here the team is reading
along, so propose each change first and write it after the user approves.

- **Glossary:** when a domain term is settled, or a term is used in two ways,
  propose the change to `CONTEXT.md` right away, in the format `domain-modeling` uses:
  the term and a short definition in plain language. Write it after the user approves.
  Create `CONTEXT.md` when the first term is settled, if it doesn't exist yet.
- **Decisions:** when a decision meets the three tests in `domain-modeling` (hard to
  reverse, surprising without context, a real trade-off), propose a decision record: the decision, the reason, and the options not chosen.
  Use the repo's convention: decision tickets in the tracker, or ADR files in
  `docs/adr/` in the format `domain-modeling` uses, as `docs/agents/grill-sessions.md` says. Create it after the user approves.
- **Only settled answers go into the docs.** A term or decision that waits on a question
  left to someone stays out until the answer comes back. Note it as pending.
- **Challenge the glossary.** If someone uses a term differently from `CONTEXT.md`,
  say so and ask which meaning is right, as `domain-modeling` does.
- List every docs change in the next ticket comment and in the grill summary.
- **Commit docs before you point to them.** A ticket comment that lists docs changes is
  read on the tracker, where only pushed files exist. Before posting it, commit and push
  the changed docs files as the "Grill docs" setting says (see "Git"), and link to them.
  If they aren't committed, say in the comment that the change is "not committed yet",
  so nobody looks for a file that isn't there.

## Mode 1: Grill

Use when the user runs `/grill-with-team <TICKET-ID>`.

1. Read the ticket, `CONTEXT.md` and the linked decision records.
   Check the code where a question can be answered from it.
   If the newest grill comment is a "Grill checkpoint", an earlier session ended before
   posting its questions. Tell the user, and continue from the checkpoint: its decisions
   stand, its lists of people, parked and held-back questions carry over, and numbering
   continues after its highest Q-number. Keep updating that same checkpoint.
   Check the branch and working copy (see "Git: at the start").
2. Ask who is present and in which role. Don't ask for anyone else yet.
   In the same message, ask whether to save checkpoints (see "Checkpoints").
   The user can change this at any time, for example "Anna joins as QA" or "PO has left".
   When someone joins, offer them the questions already left to them in this session.
3. Grill in rounds, following `grilling`: map the design tree, and ask every question
   whose prerequisites are settled together in one round. Give each question a number
   (see "Question numbers"), a suggested role, a recommended answer, and **blocking** or
   **non-blocking**. Wait for the replies to the whole round before the next one.
4. For each question in the round, the user replies in one of three ways:
   - **An answer:** record it as a decision. If it settles a term or a hard decision,
     propose the docs change (see "Keep the docs up to date"). Then go on.
   - **"Leave to <person>"** (for example "leave to Anna" or "leave to anna.lind"):
     - If the user gave a name, not a username, look the person up in the tracker
       and confirm: "Anna Lind, username anna.lind?" Never guess a username.
     - If the person has no account in the tracker, say so and ask the user whether to
       leave the question to them anyway. If yes, name them in plain text in the
       comment, and ask who will pass the question on and post their answer
       (the relay). Mention the relay instead, for example "Anna Lind (no account,
       via @ruwen)".
     - Add the question to that person's list, and go on with the next question.
     - Remember the person. If the user later says "leave to Anna" again, reuse the same username.
   - **"Park it"** without a person: add it to the unassigned list, and go on.
5. Recompute what can be asked. Questions that depend on an answer still waiting with
   someone: don't ask them yet. Keep them for a later round.
   Save a checkpoint if anything was settled, left or parked in this round
   (see "Checkpoints").
6. When nothing more can be answered in the session:
   - For each unassigned question, ask the user: "Who should answer this? Give me a name or username."
     Suggest the person already used for that role in this session, if any.
   - Show the user each person's list, so they can move a question to someone else.
7. Show the user the draft comment (format below). **Wait for approval.** Never post without it.
   If it lists docs changes, ask about committing them in the same message
   (see "Git").
8. After approval, commit and push the docs as "Git" says. Then post the comment on the ticket
   and mention each named person, using the tracker's mention syntax. Set the labels
   (see "Labels"). If a call fails, for example because the label doesn't exist, report it.
9. Tell the user what was posted, to whom, and which questions were held back.
   The questions comment replaces the checkpoint: leave the checkpoint as it is.
   Then tell them they can close this session: when people have replied, anyone can
   continue in a new session with "check answers for <TICKET-ID>".

## Mode 2: Check answers

Use when the user says "check answers for <TICKET-ID>".

1. Read the ticket comments posted after the last grill comment. A "Grill checkpoint"
   doesn't count as the last grill comment here: replies come after questions comments.
   If the newest grill comment is a checkpoint, an earlier session didn't finish:
   continue as in Mode 1 step 1.
2. For each posted question, first check **who** replied: the author of the reply
   comment, compared with the person the question was left to (its owner).
   - **The owner replied:**
     - "agree", "ok" or similar means the recommended answer is accepted.
     - A correction becomes the decision.
     - "Ask someone else" or "not me": ask the user "Leave it to whom?",
       and add the question to that person's list for the next round.
   - **Someone else replied, for themselves:** don't accept it. Ask the user:
     "Q<n> was left to <owner>, but <author> answered: '<answer>'. Accept <author>'s
     answer, or keep the question open for <owner>?" If the user accepts, the decision
     names <author>, not the owner. If not, the question stays open, and the next
     round shows <author>'s answer to the owner as input.
   - **Someone replied on behalf of the owner** (for example "writing for Anna"):
     ask the user once to confirm the relay. If confirmed, it is the owner's answer,
     marked "relayed by <author>".
   - **The owner and someone else disagree:** that is a conflict (see "Stop and
     recommend a live meeting").
   - **No reply from the owner** means the question stays open. Never assume an answer.
   Every decision on the ticket names who actually answered.
3. Summarise for the user what was decided, what is still open,
   and the held-back questions that can now be asked.
4. Continue with Mode 1 from step 3 for the new and held-back questions.
5. When no blocking question is open:
   - propose the glossary changes and decision records that were pending on answers,
     and write them after the user approves. Do this before the summary, so the
     summary lists them as done
   - show the user the decision summary (format below) and wait for approval.
     Ask about committing the docs changes in the same message
   - commit and push the docs as "Git" says, then post the summary on the ticket
   - set the labels (see "Labels"): "done", not "waiting"
   - tell the user the next step (see "Hand off to /to-spec")

## Checkpoints

Until the questions comment is posted, answers given in the room exist only in this
chat. If the session crashes or is closed, they are lost. A checkpoint saves them on
the ticket.

- **Asking:** at the start (Mode 1 step 2), ask: "Save a checkpoint on the ticket after
  each round, so nothing is lost if this session ends?" Recommended: yes.
  A "yes" is the approval for checkpoint comments in this session. It covers only
  comments in the checkpoint format below: no mentions, no labels.
  A "no" means: save a checkpoint only when the user asks, and show it first.
- **When:** after each round in which something was settled, left to someone or parked,
  and whenever the user says "save" or "checkpoint". Also offer one when the user
  wants to stop before the questions comment is ready.
- **One per session:** post the first checkpoint as a new comment. After that, edit that
  same comment if the tracker allows editing your own comments; otherwise post a new one.
  Never edit anyone else's comment.
- **No mentions, no label changes.** A checkpoint is a record, not a request. People
  are named in plain text, without the tracker's mention syntax, so nobody is notified
  before the questions comment.
- Tell the user in one line each time a checkpoint is saved.

## Git

Write `CONTEXT.md` and ADR files in the current working copy, the moment they are
approved, as `domain-modeling` does. Don't switch branches during the grill.
Git rules apply only when committing, which is needed because ticket comments link to
the docs and other people work from the repo.

**The "Grill docs" setting** in the tracker file's "Grill sessions" section says where
grill docs are committed. If it isn't set, ask the user which of these to use for this
session, and suggest running `/setup-grill-with-team` again to set it:

| Setting | Commit to | Links in comments point to |
|---|---|---|
| Branch per ticket | `grill/<ticket-id>`, created from the default branch, with a pull request | the pull request |
| Default branch | the default branch, pushed directly | the file on the default branch |
| Current branch | whatever branch the working copy is on | the file on that branch |
| Don't commit | nothing; the team handles git | nothing: "not committed yet" |

**At the start** (Mode 1 step 1, and Mode 2 when it continues the grill), check the branch
and the working copy, and tell the user in one line before writing anything:

- **Branch per ticket:** if the branch isn't `grill/<ticket-id>`, offer to switch to it:
  check it out if it exists (local or remote), or create it from the up-to-date default
  branch. A later session on the same ticket reuses it.
- **Default branch:** if the working copy isn't on the default branch, offer to switch.
- **Current branch:** if it is a branch for other work (for example `feature/payments`),
  warn: "Grill docs for <ticket> would be committed on `<branch>`. OK?"
- **Uncommitted changes:** never switch branches, stash, reset or discard over them.
  Tell the user what is uncommitted and let them decide. If `CONTEXT.md` or an ADR
  already has uncommitted changes that aren't from this grill, say so: they would end
  up in the same commit.
- If the user says no to switching, stay where you are and commit on the current branch
  for this session, after warning once.

**When committing:**

- Stage only the docs files this grill wrote or changed, by path. Never stage
  everything, and never include other changes in the working copy.
- One commit per approval, with a message naming the ticket, for example
  "Grill #7: add Review to the glossary".
- Branch per ticket: push the branch. On the first push, offer to open a pull request
  named after the ticket, linking the ticket; open it after approval, and link the pull
  request in the ticket comments. Later commits go to the same pull request.
- Commits and pushes follow the same approval as the ticket comment they belong to.
  If the push or pull request fails (for example a protected branch), report it and
  mark the docs "not committed yet" in the comment.

**When the grill is done:** with "Branch per ticket", the summary links the pull request
and tells the team to merge it before `/to-spec` (see "Hand off to /to-spec").

## Hand off to /to-spec

Matt Pocock's `/to-spec` writes the spec from the **current conversation** and the repo
(`CONTEXT.md`, ADRs). It does not read ticket comments. It also reads the docs from the
current working copy: with "Branch per ticket", merge the grill pull request first, or
run `/to-spec` on the grill branch. After an async grill, most
decisions are only in ticket comments, so tell the user, after the summary is posted:

- Run `/to-spec` now, in this session, while the decisions are in the conversation. Or:
- In a new session, first ask the agent to read the ticket and its "Grill summary"
  comment, then run `/to-spec`.
- Either way, the spec should take the decisions from the latest "Grill summary", use
  the terms in `CONTEXT.md`, and list the open non-blocking questions under
  "Further Notes", with their Q-numbers and owners, so they aren't lost.

`/to-spec` creates the spec as a new ticket. The grilled ticket stays as the record of
how the decisions were made.

## Stop and recommend a live meeting when

- two async rounds have passed and blocking questions are still open. Count only the
  "Grill questions" comments posted after the last "Grill paused" comment, so a meeting
  starts the count again. The round numbers in the headings keep counting up.
  A round only counts once it has been on the ticket for at least the **reply time**
  (see below) without its blocking questions being answered. A younger round hasn't
  had a fair chance yet.
- two people give conflicting answers
- an answer changes the scope of the ticket

**Reply time:** the "Reply time" setting in the tracker file's "Grill sessions" section,
for example "2 working days". If it isn't set, use 2 working days and tell the user to
run `/setup-grill-with-team` again to set it. Work out a round's age from the timestamp
of its comment on the ticket, not from this chat. Working days are Monday to Friday.

If the only thing missing for this trigger is time (two rounds, but the newer one is
younger than the reply time), don't recommend a meeting and don't post anything.
Tell the user when the round reaches the reply time, and to check answers again then.

When a trigger applies, don't start another round. Instead:

1. Tell the user why, and who should be in the meeting.
2. Draft a comment for the ticket (format "Comment format: live meeting needed"), so
   anyone reading the ticket sees that the grill is paused, and why.
   Show it to the user and wait for approval before posting.
3. After posting, set the "meeting" label (see "Labels").
4. After the meeting, the user runs `/grill-with-team <TICKET-ID>` or
   "check answers for <TICKET-ID>" with the meeting's decisions, and the grill goes on
   from the open and held-back questions listed on the ticket. Record the meeting's
   decisions in the next comment, marked "(live meeting)". With that comment, the
   ticket moves from "meeting" to "waiting" or "done".

## Rules

- Never answer for another person. Never guess a missing answer or a username.
- Never post, edit or label in the tracker without the user's approval. Checkpoints the
  user approved for the session count as approved (see "Checkpoints").
- Never edit or delete other people's comments.
- Everything decided ends up on the ticket, in `CONTEXT.md` or in a decision record, not only in this chat.
- If a tracker call fails, or the tracker doesn't support labels or mentions,
  report it to the user. Don't assume it worked.

## Comment format: questions

Replace `<mention>` with the tracker's mention syntax for the person.
`<who answered>` is the person who answered, with "relayed by <mention>" or
"in the room" where that applies.

- `<N>` is the async round: the number of "Grill questions" comments already on the
  ticket, plus one. Rounds asked in the room don't count. Read the ticket to find it.
- Keep the question numbers from the session (Q2, Q4, …), so answers can be matched
  to the session and to later comments. Don't renumber.
- A person who answers for more than one role: list the roles, for example `(BA, PO)`.
- Leave out any section below that would be empty.

```markdown
### Grill questions, async round <N>
Please reply in this ticket. Answer "agree", correct the recommendation,
or say who should answer instead.

**<mention> (<role>)**

**Q1 [blocking]** <question>
Recommended: <answer>
Why: <one line>

**Q2 [non-blocking]** <question>
Recommended: <answer>
Why: <one line>

**<mention> (<role>)**

**Q3 [blocking]** <question>
Recommended: <answer>
Why: <one line>

Held back for the next round:
- <held-back question in a few words> (waits on Q<n>)

**Decided so far**
- Q<n>: <decision>

**Glossary changes** (`CONTEXT.md`)
- <term>: <definition> (<link, or "not committed yet">)

**Decision records**
- <TICKET-ID or link to docs/adr/file>: <title>

**Pending docs changes** (waiting on answers)
- <term or decision>, waiting for: <mention>
```

List every held-back question by name, with the question it waits on. A later session
only has the ticket, so a count alone loses them. Held-back questions get a Q-number
when they are asked, not before.

## Comment format: checkpoint

```markdown
### Grill checkpoint
Session in progress (<date and time>). Not a request: questions are posted later.
Present: <name (roles)>

**Decided in the room**
- Q<n>: <decision>

**To be left to** (named in plain text, not mentioned)
- Q<n> [<role>, blocking/non-blocking]: <question>. Recommended: <answer>. For: <name, username>

**Parked** (no person yet)
- Q<n> [<role>, blocking/non-blocking]: <question>. Recommended: <answer>

**Held back**
- <held-back question in a few words> (waits on Q<n>)

**Docs changes**
- <change> (approved and written / proposed, not approved yet)
```

Leave out any section that would be empty.

## Comment format: live meeting needed

```markdown
### Grill paused: live meeting needed
<one or two sentences: which trigger, and what exactly happened>

**Decided**
- Q<n>: <decision> (<who answered>)

**For the meeting** (<roles or mentions who should attend>)
- Q<n>: <question>, with the answers given so far and who gave them
- <new point to decide, for example a scope change>

**Open and held back** (asked after the meeting)
- Q<n>: <question>, owner: <mention>
- <held-back question in a few words> (waits on Q<n> or on the meeting)
```

Leave out any section that would be empty.

## Comment format: decision summary

```markdown
### Grill summary
**Decided**
- Q<n>: <decision> (<who answered>)

**Open (non-blocking)**
- Q<n>: <question>, owner: <mention>

**Glossary changes**
- <term>: <definition>

**Decision records**
- <TICKET-ID or link to docs/adr/file>: <title>

**Pending docs changes** (waiting on answers)
- <term or decision>, waiting for: <mention>
```

Leave out any section that would be empty. Link to committed docs files; mark
uncommitted ones "not committed yet".
