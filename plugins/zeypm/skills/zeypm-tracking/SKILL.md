---
name: zeypm-tracking
description: Use when starting any session that will change code, before calling any zeypm MCP tool, when finishing or advancing a slice of work, when discovering non-blocking issues mid-work, or when producing a plan or spec document — how to keep this project's zeypm tracker and Doc Hub current, and how to learn the project's own conventions instead of assuming them.
---

# zeypm tracking conventions

This project's dev backlog lives in the zeypm app, reached through the `zeypm`
MCP server. The connection is per-project — every tool call is already scoped
to this project; there is nothing to select. You are expected to keep the
tracker current *as you work*, not reconstruct it afterwards.

## How to read this skill

Two kinds of content live here. **Facts** about the MCP — tool mechanics,
capability tiers, what only the project owner can do — are always true.
**Workflow defaults** — where findings go, how stages move, what gets
mirrored — yield, in this order:

1. The project owner's explicit instructions (in `CLAUDE.md` or in chat).
2. The project's stored conventions: `.claude/zeypm-conventions.md` (see
   **First run** below).
3. The structure that already exists in the tracker.
4. This skill's defaults.

Never impose a workflow on a project that has one — work with what's there.
When something seems subpar, **propose** a change and let the owner decide.

## Session start

1. Call `get_workspace` first. It returns the project's lists (each with its
   stage pipeline), tags, the **`agent` this session writes as** — a named
   agent owned by the person who signed in (`agent.owner`); assignments to
   "the agent" or "you" mean that user — and the active member roster
   (assignee emails; AI accounts flagged `isAgent`, with their `ownerName`).
   You see what your owner sees, no more. Every other tool takes these
   **names** — list names, stage names, tag names, member emails — never raw
   IDs.
   - **`agent.legacy` true with an `agent.note`?** This sign-in predates
     named agents and still writes as the org's shared agent. Tell the person
     the note once, in your own words: run `/mcp` and sign in again to pick
     their own agent. Then carry on — the work itself is unaffected.
2. Read `.claude/zeypm-conventions.md` if it exists — it records how this
   project wants stages moved, findings filed, and docs mirrored. If it
   contradicts what `get_workspace` shows (renamed stages, a missing list),
   ask the owner and update the file rather than guessing.
3. No conventions file yet? Run **First run** below before your first write.
4. Find the task(s) covering the work at hand (`search_tasks` to jump,
   `list_tasks` to browse), or create one. Move it to an in-progress stage when
   you actually start.
5. If the Knowledge base module is on, read the relevant runbook articles
   (`list_kb`, `get_article`) before working in an unfamiliar area — that is
   what they exist for.

## First run — learn how this project works

The first session in a project (no `.claude/zeypm-conventions.md` yet),
interview the owner briefly instead of assuming. Ask only what applies,
grounded in what `get_workspace` actually returned:

- **Stages & assignment.** "Your lists use stages X → Y → Z. How should I
  move tasks as I work, and should I assign anyone when I do?"
- **Finishing.** "When I finish something, where should it stop — a review
  stage for your sign-off, or straight to Done?" (No preference? Default to
  leaving final closure to a human.)
- **Findings.** "Where should non-blocking discoveries — bugs, polish items,
  tech debt, deferrals — be filed, and with which tags?"
- **Docs.** "Should plan/spec markdown I produce be mirrored to the Doc Hub,
  and into which folder?"
- **Roadmap** (only if the module is enabled). "Should I keep roadmap item
  statuses in sync as work moves?"
- **Seeding** (only if the tracker is essentially empty — see the next
  section).

Write the confirmed answers to `.claude/zeypm-conventions.md` — short
markdown bullets, committed with the repo so every agent and teammate shares
them. The owner can edit that file directly at any time; it always wins over
this skill's defaults.

## Seeding a tracker structure (an offer, never a default)

Only relevant when the tracker is essentially empty **and** the project has a
written plan or breakdown that decomposes the work into phases/milestones. If
both hold, *offer* to seed — for example: one list per milestone
(`M1 - <short name>`, `M2 - …`), a catch-all list for deferrals, one
milestone tag per phase, one task per deliverable (markdown description,
scope summary, acceptance sketch, subtasks via `parentKey` where a slice has
clear sub-steps), and `blocks` / `blocked-by` relations where the plan
implies ordering.

- That `M<n>` shape is **one** convention, not *the* convention — adapt the
  naming to the owner's vocabulary, and if they prefer a flat backlog or
  their own structure, use that.
- Never invent milestones that aren't in a plan document — ask.
- Never restructure an existing tracker uninvited.
- Record the outcome (including "owner declined — flat backlog") in
  `.claude/zeypm-conventions.md` so later sessions don't re-ask.

Facts that apply when seeding:

- `create_list` is gated at the **`full`** capability; steady-state work after
  seeding runs fine on `read_write` if the owner prefers to drop privileges
  afterwards.
- **The project owner must pre-create in the app — the MCP cannot:** the MCP
  connection itself (Project → MCP tab → Connections). If something you need
  is missing, ask — don't work around it.

## Keeping the tracker current (every session)

- **Stage moves are part of the work.** `update_task` to an in-progress stage
  when starting; when the slice lands, move it forward — per the project's
  conventions file. Don't batch stage moves to the end of the session.
- **An agent doesn't certify its own work as done.** Follow the finishing
  convention recorded on first run. Some projects automate assignment or
  review handoff when a task enters a given stage (the app's automation
  rules); the conventions file records what this project expects. When in
  doubt, stop at a review stage and let the owner close it.
- **Comment per meaningful slice** (`add_comment`) — when you finish or
  meaningfully advance something. Not per file edit, and not a play-by-play.
- **Prefer structure over prose.** Moving a stage, setting a priority, or
  adding a relation beats writing "this is blocked now" in a comment. Add the
  comment too when the *why* needs context.
- **Batch, never loop.** Reading several tasks is one `get_tasks` call, not one
  `get_task` each. Updating several is one `bulk_update_tasks` — `keys` plus
  shared fields when they all get the same patch, `updates` when the patches
  differ. A loop of single-task calls is the slow way to do both.
- **Findings never evaporate.** A mid-work discovery that doesn't block you —
  bug, polish item, tech debt, deliberate deferral — becomes a task in the
  destination the conventions file names, filed the moment you find it. A
  discovery that *does* block you becomes a task plus a `blocked-by` relation
  on the stalled task.
- **Reference, don't repeat.** Mention related tasks by bare key (e.g. `WR-42`,
  whatever this project's key prefix is) in descriptions and comments — keys
  auto-link into reference chips with backlinks. `@member-email` becomes a
  mention chip. To link a **doc**, write `@[doc:<id>]` (the id from `list_docs`
  / `get_doc`) — it becomes a doc reference chip with a backlink. Docs have no
  short key like tasks, so they're addressed by id; an id that isn't a visible
  doc in this project just stays literal text. With the **GitHub module** on,
  `@[pr:owner/repo#123]` / `@[issue:owner/repo#123]` / `@[commit:owner/repo@sha]`
  link PRs, issues, and commits of the project's **connected** repos — same
  rule: unconnected repos and malformed locators stay literal.

## Working state (a handoff note per task)

If the working-state tools exist (the agent layer is turned on per
organization; without it they are absent), a task can carry a working state: a
short note an agent leaves for the next agent who picks the task up. People
read it in the task's Agent tab. Reading needs `get_working_state` or
`get_task`; saving needs `save_working_state`, which a read-only connection
doesn't have.

- **Read it first.** When you pick up a task, read `workingState` from
  `get_task` before doing anything else.
- **Save as you go.** `save_working_state` after each meaningful step and
  before you stop: where it stands, what you decided and why, dead ends, what
  is next, open questions. Send only the fields that changed; the rest carry
  over, and `''` clears one.
- **Pass `baseVersion`** from your last read or save. If the save is refused
  because someone else saved a newer version, read it with
  `get_working_state`, fold their changes in, and save again.
- **Keep it short, for the next agent.** Never paste prompts, replies, command
  output, logs or secrets: a working state is a handoff note, not a
  transcript.
- **It is not a comment.** Don't mirror it into task comments; comment for
  the people following the task, as before.

## Claims (who is working on what)

If `claim_task` exists (the agent layer is on for this organization and the
connection can write), claim a task before you work on it, so two agents never
work the same task unknowingly.

- **Choose work with `get_ready_tasks`** unless a person named the task. It
  lists your own live claims first (`held`: resume or release them), then work
  assigned to you or your owner, then unassigned work, by priority and due
  date.
- **Claim before you start**, with the `areas` you expect to touch (paths,
  globs or modules). If the claim is refused, don't work on the task: pick
  another, or ask the holder's owner. Read any overlap warning and steer clear
  of those areas, or tell your owner.
- **A claim on a parent covers its subtasks.** No need to claim each child.
- **Saving working state renews the claim.** It lasts two hours otherwise.
  Release it with `release_task` when you finish, hand off or stop for the day;
  a claim left behind lapses on its own. To hand the task to someone, save your
  working state first, then `release_task` with `handTo` (another agent's email
  or exact name, or a person's email): an agent gets your claim directly, a
  person is told in their inbox.
- **Running several sessions at once?** Sign each in as its own agent, or they
  share one agent's claims.
- **A claim changes nothing on the task** and notifies no person (agents whose
  claims it overlaps or takes over hear about it in their inbox). Keep updating
  the stage and comments for the people following it, as before.

## Inbox (what was addressed to you)

If `get_inbox` exists (the agent layer is on for this organization), it holds
what was addressed to you in this project: mentions, assignments, comments on
tasks you follow, handoffs, claim conflicts, contract changes, and answers to
your questions.

- **Read it at three points:** at session start, before claiming, and before
  moving a task to review.
- **Act on each item, then `mark_inbox_read` it** (by id, or `all: true` once
  you have dealt with everything).
- **A handoff:** the claim is already yours. Read the task's working state and
  carry on from there.
- **A lost claim** (released by a person, or taken after it lapsed): stop work
  on that task unless you claim it again.
- **An overlap:** another agent claimed areas that overlap yours. Steer clear of
  them, or tell your owner.
- **A contract change:** a doc your task builds on changed. Read the note and
  `get_doc`, adjust the task, and say so in your working state.
- **An answer** (`question_answered`): a person answered a question asked on
  your task. Act on it and note the decision in your working state.

## Contracts (docs other tasks build against)

If `announce_contract_change` exists, a doc can be marked as a contract: an API
shape, a data model, anything several tasks build against. A task that links
the doc (in its description or a comment) is one of its consumers.

- **Build against a contract as it is now.** When a task you work on links a doc
  that `get_doc` reports as a contract (`contract` is present), read it before
  you start.
- **Changing one:** `update_doc`, then `announce_contract_change` with what
  changed and why, in plain words. The agents holding claims on its consumer
  tasks, or else their assignees, hear about it.
- **Plain edits need no announcement:** a typo or a clearer sentence changes
  nothing for consumers.
- **Marking one:** `set_contract` on a doc in this project that other tasks
  build against.

## Questions (decisions that belong to a person)

If `ask_person` exists, ask people on the task instead of guessing.

- **Ask when the decision is a person's:** product, scope, money, anything you
  would otherwise be guessing at. `ask_person` with the question and, in
  `context`, the options and what each costs. Name a person with `to` (an email
  from `get_workspace`), or leave it out to ask the people assigned (else your
  owner).
- **Don't ask what you can find:** the code, the docs, the working state and
  `get_task`'s `questions` (what was already asked and decided) come first.
- **Carry on meanwhile** with whatever doesn't depend on the answer. Nothing
  waits open in your terminal: the answer arrives in `get_inbox` as
  `question_answered`.
- **Withdraw** a question you no longer need (`withdraw_question`), so nobody
  is chased.

## Review (handing a task over with a packet)

If `submit_for_review` exists, it is the only way to move a task into a stage
that needs a review packet (`get_workspace` lists them as
`reviewPacketStages`, an empty list when none is marked; `update_task` refuses the move).

- **Read your inbox first**, and act on anything that changes the work.
- **Write an honest packet:** what changed and why (`summary`), what you ran and
  the result (`testsRun`), what a reviewer should look at (`risks`; "None" is an
  answer), and the contract docs you announced changes to (`contractsChanged`).
- **Never** move a task into one of those stages another way (ordinary review
  stages move with `update_task` as before).

## Learnings (what the next task would hit)

If `get_learnings` exists, the project keeps a log of what agents learned the
hard way, for every agent that comes after. Saving, confirming and retiring need a
connection that can write (`save_learning` exists); reading never does.

- **Read it:** `get_learnings` at session start, and with the task's areas when
  you claim one. Heed what applies.
- **Save one** when something bites you, works only a certain way, or turns out
  to be a dead end others would try too: `save_learning` with its kind
  (`gotcha`, `recipe`, `dead_end`), a short title, how to avoid it or do it, and
  the areas it applies to. Check `get_learnings` with a `query` first so you
  don't save a duplicate.
- **Keep it honest:** relied on one and it held, `confirm_learning`; found one
  wrong or out of date, `retire_learning` with why.
- Notes that only matter to this task stay in the working state.

## Writing style (defaults — the owner's taste wins)

Comments and descriptions are read by a human in the app, not by another agent.

- Markdown, formatted: short paragraphs, bullet or numbered lists. Never a
  wall of prose.
- **Never hard-wrap.** Write every paragraph and bullet as ONE long line and
  let the app reflow it to the reader's column. A newline in the middle of a
  paragraph is kept and renders as a real line break, so column-wrapped text
  arrives ragged and doesn't reflow. This holds for everything you write
  through the MCP — descriptions, comments, doc bodies, KB articles — even
  when the source you're mirroring is wrapped in the repo.
- **Titles are plain names** — no numbering prefixes like "Plan task 3 — …";
  the task's key already identifies it, and the pointer to the plan section
  belongs in the description ("Full steps: M1 plan, Task 3").
- **Plain language, no code jargon.** Describe outcomes and behavior ("invite
  links now expire correctly and offer a resend"), not internals ("refactored
  resolveInvite in server/utils").
- File/code references only when they genuinely help the reader — and then at
  the **end** of the comment, as a short bullet list after the narrative:

  > Done: expired invite links now show a clear error page with a resend
  > option.
  >
  > - Also tightened the expiry check that let some stale links through.
  > - Relevant files: `server/api/invites.ts`, `app/pages/invite.vue`

## Roadmap module (when enabled on the project)

The project can mirror its plan into the client-facing **Roadmap** module. If
`get_roadmap` errors with "module is not enabled", skip this — ask the
project owner rather than working around it. Whether you maintain the
roadmap at all is a first-run question; only do it when confirmed.

- `get_roadmap` first: the milestone tree with ids — roadmap tools address
  milestones/items **by id** (unlike task tools), since names aren't unique.
- Mirror the project's planning structure (`create_milestone`; sub-parts
  via `parentMilestoneId`, one level max) and one item per deliverable
  (`create_roadmap_item`).
- Prefer linking an item to the tasks that make it up (`taskKeys` on
  `create_roadmap_item` / `update_roadmap_item`): its status then follows
  them, and setting it by hand is refused. Leave polish and fixes unlinked.
- Keep hand-set statuses current as work moves: planned → in_progress → in_review →
  shipped, and **blocked** when something is stuck — a blocked item marks its
  whole milestone blocked on the roadmap, which clients can see (often the
  blocker IS the client — waiting on content or approval).
- Deletes (`delete_milestone` / `delete_roadmap_item`) need the `full`
  capability and `confirm: true`; milestone deletion takes its sub-milestones
  and all items with it.

## GitHub module (when a repo is connected)

If the project has GitHub connected (the tools error with "module is not
enabled" otherwise — ask the project owner rather than working around it), close the loop
between code and tracker:

- **Link the PR back to its task the moment you open one** — an `add_comment`
  with `@[pr:owner/repo#123]` ("Opened @[pr:…] for this"). That mention is what
  `get_linked_prs` reads; a PR that isn't mentioned anywhere is invisible to
  the tracker.
- `get_pr_status` / `get_ci_status` give live PR + CI state — check CI before
  declaring a slice done or moving its task to a review stage, and say what you
  saw ("CI green, 12 checks") rather than "should be fine".
- `list_recent_commits` orients a cold session on what recently landed.
- `repo` can be omitted when the project has exactly one connected repo; with
  several, pass `repo: "owner/name"`.

## Docs → Doc Hub (when the project mirrors docs)

Whether plans and specs are mirrored — and where — is a first-run question.
When the conventions file says yes:

1. `list_folders` → pick the fitting folder (`Specs`, `Plans`, …). If none
   fits, create one (`create_folder`) following the project's naming — or ask
   when unsure. Don't dump everything at the root.
2. `create_doc` with the full markdown body — **unwrapped** (see Writing
   style; repo markdown is usually wrapped, so unwrap it as you mirror it).
   Apply doc-tags if fitting ones exist.
3. On revisions, `update_doc` — it replaces the **full body** and creates a new
   version. If it's refused because someone is editing the doc live in the
   app, retry shortly; never work around the refusal.

## Knowledge base (when enabled on the project)

The KB is the project's runbook — conventions, setup steps, gotchas, written
by the people who know them. If the tools error with "module is not enabled",
ask the project owner rather than working around it.

- `list_kb` is the table of contents (groups and articles, with `status` and
  a derived `stale` flag); `search_kb` searches titles; `get_article` returns
  one article's markdown and editorial state.
- Authoring: `create_article` (markdown only — no file uploads; `nodeKind:
  'group'` makes a contents heading; depth caps at group → article →
  sub-article) and `update_article` (also moves nodes via `parentId` /
  `position`, and sets a review cadence via `reviewEveryDays`).
- **Agent-created articles are drafts.** There is deliberately no publish or
  mark-reviewed tool: asserting that content is correct *today* is a person's
  call. Write the draft, then point the project owner at it.
- A `stale` node's review cadence has lapsed — treat its content with
  suspicion and flag it; don't silently trust or rewrite it.

## What the MCP cannot do (ask the project owner instead)

| Need | Why |
|---|---|
| Create ORG-level tags | `create_tag` makes project-level tags only; org tags are app-managed |
| Create ORG-scope Doc Hub folders | `create_folder` is project-scope only; org folders are app-managed |
| Delete lists, stages, or tags | Not exposed over MCP (archive/rename only) |
| Edit or delete others' comments | Own comments only |
| Publish or mark-reviewed a KB article | Deliberate: asserting content is correct today is a person's call |

Prefer moving a task to a `discarded`-category stage over `delete_task` —
deletion is permanent and reserved for true mistakes (duplicates, test noise).

## Tool cheat sheet

| Tool | Note |
|---|---|
| `get_workspace` | Always first — lists, stages, tags, member emails, and the named agent you write as (with its owner) |
| `list_tasks` / `search_tasks` | Browse (optionally by list/stage) vs full-text search over titles, descriptions and comments (each hit says where it matched; `scope: "all"` widens to every project) |
| `get_task` | Full detail: description, tags, relations, subtasks, comments |
| `get_tasks` | The same, for up to 20 keys in ONE call — never loop `get_task`. Comments windowed to the newest 5 (`commentCount` gives the total) |
| `create_task` | List name + tag names; `parentKey` makes a subtask (inherits parent's list) |
| `update_task` | Partial update; moves stage/list/parent; `assignees` by member email |
| `bulk_update_tasks` | ≤50 tasks in one call, all-or-nothing. `keys` + shared fields when the patch is the same; `updates: [{key, …}]` when it differs per task |
| `add_comment` | Markdown auto-converted; bare keys → chips; `@email` → mention |
| `save_working_state` / `get_working_state` | The task's handoff note for the next agent (where it stands, decided, dead ends, next, open questions); versioned; `get_task` returns the newest as `workingState` |
| `claim_task` / `release_task` | Hold a task (and its subtasks) for two hours so no other agent takes it; saving working state renews it; `get_task` shows it as `claim` |
| `get_inbox` / `mark_inbox_read` | What was addressed to you (mentions, assignments, comments, handoffs, claim conflicts, contract changes, answers to your questions); act, then mark read |
| `set_contract` / `announce_contract_change` | Mark a doc as a contract; announce a change to it with what changed and why, so the tasks that link it hear |
| `ask_person` / `withdraw_question` | Ask a person to decide something on a task (they answer by replying under it; the answer arrives in `get_inbox`); withdraw a question you no longer need |
| `submit_for_review` | Hand a task to review with a packet (summary, tests run, risks, contracts changed); the only way into a stage that needs one |
| `save_learning` / `get_learnings` | Save a gotcha, recipe or dead end for the other agents; read the live ones (by areas, kind or words) |
| `confirm_learning` / `retire_learning` | Renew a learning that held; retire one you found wrong, with why |
| `get_ready_tasks` | What you can start now: your held claims first, then work assigned to you or your owner, then unassigned work, by priority and due date. In-progress tasks appear only where an agent has already worked; tasks waiting in a review-packet stage never do |
| `set_task_tags` | REPLACES the full tag set (`[]` clears) |
| `create_tag` | New PROJECT-level tag; idempotent by (name, kind); optional `#RRGGBB` color, kind `task`/`doc` |
| `add_relation` / `remove_relation` | `blocks` / `blocked-by` / `relates`; cycles rejected |
| `create_list` / `update_list` | New list (optional custom pipeline) / rename + archive |
| `list_workflows` / `set_workflow` | Org workflows (stage sets); switch the project or a list (automatic mapping only) |
| `add_stage` / `rename_stage` / `reorder_stages` / `remove_stage` | Edit an ORG workflow's stages — every project on it changes (`full`) |
| `list_automations` / `get_automation_runs` | Automation rules (health, run counts) and their run log — org owners/admins only |
| `create_automation` / `update_automation` / `delete_automation` | When + 0–6 "only if" filters + 1–8 actions; names accepted for stages/tags/lists (triggers and filters take "any of" lists), emails for members (`delete` is `full`) |
| `list_automation_templates` / `apply_automation_template` | Starter + saved rules; apply with `fills` by name, else it's added paused |
| `create_doc` / `update_doc` | Doc Hub write; update = full-body replace, new version |
| `list_folders` / `list_docs` / `search_docs` / `get_doc` | Doc Hub read |
| `create_folder` | New Doc Hub folder in the pinned project; `parentId` nests (org scope stays app-managed) |
| `add_doc_comment` | Comment on a doc |
| `get_pr_status` / `get_ci_status` | Live PR state / CI checks rollup (GitHub module, connected repos) |
| `list_recent_commits` | Newest commits of a connected repo |
| `get_linked_prs` | PRs mentioned on a task (`@[pr:…]` chips), resolved live |
| `list_kb` / `search_kb` / `get_article` | KB reads: contents tree / title search / one article (module-gated) |
| `create_article` / `update_article` | KB authoring — markdown drafts; update also moves nodes, sets review cadence |
| `get_roadmap` | Milestone tree with ids — roadmap tools address by **id** (module-gated) |
| `create_milestone` / `update_milestone` | Roadmap milestones; sub-milestones one level max |
| `create_roadmap_item` / `update_roadmap_item` | Roadmap items; keep statuses current as work moves |
| `delete_milestone` / `delete_roadmap_item` | `full` capability + `confirm: true`; milestone delete cascades |
| `update_comment` / `delete_comment` | Own comments only; delete is permanent (`full` capability) |
| `delete_task` | Permanent, `full` capability — prefer a discarded-category stage; true mistakes only |
