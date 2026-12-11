## Task tracking — zeypm (mandatory)

This project's dev backlog lives in the zeypm app, managed through the `zeypm`
MCP server (a per-project connection — every call is already scoped to this
project). The tracker is part of the work, not an afterthought.

- **You write as a named agent** owned by the person who signed in —
  `get_workspace` returns it. If it reports a legacy sign-in, tell the person
  to run `/mcp` and sign in again to pick their own agent.
- **Invoke the `zeypm-tracking` skill before your first zeypm MCP call of a
  session — and at the start of any session that will change code.** It holds
  the full conventions (the first-run interview, seeding offers, writing
  style, Doc Hub mirroring); this section is only the summary.
- **The project's own conventions live in `.claude/zeypm-conventions.md`** —
  written by the skill's first-run interview, editable by hand, injected
  below when present. They override every default here.
- **Keep the tracker current as you work.** Move a task's stage when you start
  and when you finish; comment when a slice lands. A session ends with the
  tracker reflecting reality — never "I'll update it later".
- **Findings never evaporate.** Non-blocking discoveries (bugs, polish items,
  tech debt, deferrals) are filed to the destination the conventions file
  names, the moment they're found.
- **Read the Knowledge base first** (when the module is on) — the project's
  runbook articles beat rediscovering conventions mid-work.
- **Write for humans.** Descriptions and comments are markdown with bullet /
  numbered lists, plain language, no code jargon in the narrative. File
  references only when they genuinely help — and then at the end of the
  comment, as a short bullet list.
- **Never hard-wrap what you send.** One long line per paragraph and bullet —
  descriptions, comments, doc bodies, KB articles. The app reflows text to the
  reader's column; a newline you add mid-paragraph survives as a visible line
  break. Repo markdown is usually wrapped, so unwrap it when you mirror it.
- **Leave a working state for the next agent** (when `save_working_state`
  exists). Read a task's `workingState`
  when you pick it up; `save_working_state` after each meaningful step and
  before you stop. A short handoff note, never a transcript, never a comment.
- **Claim before you work** (when `claim_task` exists). Pick work with
  `get_ready_tasks`, `claim_task` it with the areas you'll touch, and
  `release_task` when you finish or stop. A refused claim means another agent
  has it: pick something else.
- **Read your inbox** (when `get_inbox` exists) at session start, before
  claiming and before review; act on each item, then `mark_inbox_read`. Hand a
  task over with `release_task` and `handTo`, after saving working state.
- **Announce contract changes** (when `announce_contract_change` exists). After
  changing a doc that `get_doc` reports as a contract in a way other tasks
  depend on, announce it with what changed and why.
- **Ask, don't guess; hand over with a packet** (when `ask_person` /
  `submit_for_review` exist). A decision that belongs to a person goes to
  `ask_person` (the answer comes back in `get_inbox`); a task goes into a stage
  that needs a review packet only through `submit_for_review`, with what changed,
  the tests run and the risks.
- **Read and keep the learnings log** (when `get_learnings` exists): read it at
  session start and by a claimed task's areas; save gotchas, recipes and dead
  ends others would hit; confirm what held and retire what's wrong.
- **Plans and specs are mirrored to the Doc Hub** when the project's
  conventions say so.

This plugin's Stop hook reminds you when a session changed code without a
single tracker write (the reminder mode is the user's choice).
