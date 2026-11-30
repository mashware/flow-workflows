# Changelog

All notable changes to the **flow** plugin, newest first. This file is bundled with the
plugin and is what `/flow:news` reads to show you what changed since your previous version.

The canonical, richest notes live in the [GitHub Releases](https://github.com/mashware/flow-workflows/releases).

## v0.121.0 — The console has one name: ticket, title and the plan's MR  ·  2026-11-30

**In short**
- **One shape for every console.** Ivy names each console `<ticket> <title>`, plus `#<n>` when the work is a plan of
  several MRs/PRs and the session is on the n-th — `MT-111 My title #3`. Before, the same terminal showed
  `MT-16768`, `MT-16770 Allow AI apps…` or Claude Code's own phrase (`Reanudar trabajo MT-16746`) depending on how the
  session had started.
- **A session on the main checkout is named too.** When the code lives in a worktree and the session stays on the main
  checkout, the branch there is the default one and the work was never found: a `resume` kept Claude Code's phrase, and
  a `start` stayed on the bare ticket for good. Now the identifier the command was given finds the work, and the session
  remembers it on its following prompts.
- **Still one prompt behind after `start`.** Claude Code only lets a hook rename the session when you send a message, so
  the console reads `MT-16768` until your next one, then the full name.

## v0.120.0 — The panel opens with `start`, and the console is named by the command that starts the work  ·  2026-11-25

**In short**
- **The panel shows up from the first moment.** `/flow:feat:start` and `/flow:bug:start` publish a minimal panel before
  reading the ticket — the identifier and `Now: reading the ticket and the repo` — instead of leaving the console empty
  until the work folder exists. The full panel replaces it as soon as it does. Needs the terminal's panel tools (Ivy);
  without them nothing changes.
- **The console is named by the start command itself.** In Claude Code, sending `/flow:feat:start 258` (or `bug:start`,
  `MT-1234`) titles the session `#258` in that same turn; the next prompt completes it to `#258 <title>`. Before, the name
  only appeared one prompt after the work existed. A start with free text and no identifier is still named on the
  following prompt, and a name you chose is still never overwritten.

## v0.119.0 — Ivy names the console after the task, not the opening phrase  ·  2026-11-24

**In short**
- **The console is named after the task.** In Claude Code, the session title becomes `<ticket> <title>` of the work on
  your branch (`#258 …`, `MT-1234 …`), so a terminal that follows the session title — Ivy does — shows it. Before, it kept
  the phrase Claude Code generated from the start of the conversation, while flow already knew the task.
- **It follows you between tasks.** The name is set on each prompt from the work of the current branch, so switching
  task renames the console. It appears on the prompt after a work starts, since the hook runs when you send a message.
- **A name you chose stays.** A session you named with `/rename` is never overwritten, and neither is a console you
  renamed in Ivy; the hook only replaces an empty title or one it set itself.
- **Ivy needs no change** for Claude Code. Codex, OpenCode and zcode publish their own titles and are unchanged.

New hook `hooks/session-title.sh` (a `UserPromptSubmit` hook), with its test `script/tests/session-title.sh`; `doctor`
now checks its executable bit.

## v0.118.1 — The roadmap actually reaches Ivy's board, and a console sits in its milestone from the start  ·  2026-11-24

**In short**
- **The plan is now sent.** v0.116.0 told `next`, `daily`, `start` and `ship` to publish the roadmap to the terminal's
  board, but as a clause at the end of the roadmap step — and it was skipped. In one repo with `roadmap.path` set,
  three works published their panel inside Ivy 13, 25 and 33 times and never called `plan_get`; one even loaded the
  plan tools and never used them. The board said *no roadmap*.
- **Publishing is its own step in each of the four commands**, in a fixed order (load `plan_get`/`plan_set` with the
  panel tools, translate, `plan_get`, `plan_set` when it changed, place the console), and every stop of a command
  that published says `plan: published`, `plan: unchanged` or `plan: <error>`. A plan that is on with no such line at
  the stop is a skipped step anyone can see.
- **A console whose row had no ticket yet now sits inside its milestone.** Placement only looked for the work's
  ticket in the ticket cells, and a row usually gets its ticket when its work starts — so the works that most needed
  a place landed in *Off the plan*. Now the row the work is linked to places it: in its milestone at `start`, on its
  deliverable once `ship` fills the ticket cell. No id is ever invented from the work's ticket.

## v0.118.0 — After you answer, the agent is told to stop claiming you in Ivy  ·  2026-11-19

**In short**
- **The "waiting on you" tab in Ivy now clears right after you answer.** v0.116.1 cleared the answered decision from
  the panel's files, but Ivy paints what the agent publishes over its MCP and reads no file while it does, so only
  the agent can drop the claim — and it often forgot. Now the plugin's hook, right after a question is answered
  under Claude Code, tells the agent to republish without the decision before doing anything else.
- **It also works when the session sits in the main checkout and the work lives in a sibling worktree.** The reminder
  then names no work and touches no file: several sessions share that checkout, and the hook cannot tell whose work is
  whose.
- **flow's rules name Ivy's tools as they are** (`mcp__ivy__panel_set`), and `/flow:doctor` says the panel channel
  works only when `panel_get` answers.
- **What flow does with the rest of Ivy's MCP is written down**: the roadmap goes to the plan as before; the panel is
  never retired (its `done` is the signal you read when you come back) and no auxiliary consoles are opened (flow
  delegates to subagents, and a console stops answering once you type in it).

## v0.117.0 — The review count reads one name per reviewer, and GitLab squash merges count their escapes  ·  2026-11-17

**In short**
- **`flow yield` counts each reviewer once, whatever its agent was called.** Over four real repos the same role
  showed up under three or four names (`comment-analyzer`, `pr-review-toolkit:comment-analyzer`, `comments`…),
  so its rounds were split and almost no role ever reached the twenty needed to judge it. Now they add up: the
  same 192 works judge three roles at XS+S where before they judged two, and `comments` sits at 19 rounds with
  23 findings only it raised.
- **A bug whose commit went through a GitLab MR merged with "squash + merge commit" is now charged to that
  review.** GitLab writes `See merge request …!N` on the merge, not on the squash commit, so `flow escape` found
  nothing — one real bug in a real repo came back "inside no reviewed range" although two reviews had read it.
  A bug already investigated keeps no escape until `escape` is run again from its branch.

`yield` folds, on read, a plugin namespace (`<plugin>:<agent>` is the agent), an agent's own name into the role
it filled (`pr-test-analyzer` → `tests`, `type-design-analyzer` → `types`, `red-team-web-security` → `red-team`…),
a section number followed by a word (`§5.5 idiom`, `3.5 targeted`) into its pass, and every re-review round
(`rereview`, `delta-reviewer`, `built-in-rereview`…) into `panel:re-review`, which is no reviewer. Every
spelling it folds is still listed under "Spellings read as". When the suspected commit names no MR/PR itself,
`escape` reads the innermost merge that brought it in through its second side and names a GitLab MR; a merge
naming none — a local merge, a back-merge of the base — is passed over, so a base commit back-merged into a
branch is never charged to that branch's MR.

## v0.116.1 — An answered question stops claiming you on the panel  ·  2026-11-12

**In short**
- **Answering the agent's question clears it from the live panel, the board and the control-room card at once.**
  Before, the panel kept saying "waiting for you" until the agent remembered to rewrite its notes — in one real
  session, 18 minutes after the answer, while the agent worked on.
- **Only a real answer does it.** A question dismissed, rejected or left unanswered (the 60-second timeout)
  leaves the panel as it was; the rest of what the panel said — what is running, what is next, the blockers —
  stays.
- **The panel claims you only while a decision is on it.** A `wait` written by hand with no decision behind it
  no longer raises the flag.

The plugin's hook, which already repainted the panel when the work's files changed, now also watches the
question tool: when Claude Code's `AskUserQuestion` (or Codex's `request_user_input`) comes back with a real
answer — read from the tool's response alone — and the panel input holds a `decision`, it copies the input aside
as `panel-answered.json` and renders, through `panel.publish_cmd` too. While the input is still that copy,
`flow-workflows panel` leaves its `decision` and `wait` out; the agent's own file is never rewritten, so the next
one it writes asks again. Any other tool call costs what it did. The CLI no longer honours `attention: "wait"`
without a `decision` (it says so on stderr), and flow-core stops suggesting the agent write `attention` at all:
`block` and `done` are the only values it writes by hand.

## v0.116.0 — The board shows the roadmap, and each console hangs from its deliverable  ·  2026-11-12

**In short**
- **Every panel's MR/PR list starts folded**, with a header that says how many have merged (`MRs ── 2/4 merged`).
  Merged MRs/PRs are reference; the plan being built, what is running now and the question waiting on you stay
  open, each block under its own header.
- **The roadmap reaches the terminal's board as the project's plan.** With `roadmap.path` written in the FLOW
  config and a terminal that paints a board, `next`, `daily`, `start` and `ship` publish it — milestones, their
  "done when", dependencies, every deliverable with its state and ticket, and the work that is not code.
- **Each state is copied as the file says it**: done, in progress, pending — a word flow cannot place goes
  without a mark, and a stale row is published stale. The board counts; flow does not judge.
- **A console hangs from its deliverable** when the work's ticket is in that row's ticket cell. When it is not,
  the panel says nothing, and the board shows the console off the plan — which is what it is.

The terminal flow publishes to grew a project board: block headers that can start folded, one plan per
repository shared by its worktrees, and a panel field that places each console on that plan. The longest block
of every panel was the MR/PR train, open in full long after its MRs had merged; a repo that keeps its plan in
a roadmap file — which flow already read to choose the next work — showed nothing on the board; and every
console showed as off the plan.

How: `flow-workflows panel` now opens the train with a folded `section` header and gives the plan's steps a
block of their own; it copies `milestone` and `deliverable` from `meta.json.roadmap` into every render.
flow-core §10.1 says how the roadmap becomes the plan document — ids from the headings' codes, `done_when`
from the closing criterion, `depends_on` from the order table, item ids from the ticket or the one requirement
code a row cites — and when it is published with `plan_set` (after a `plan_get` that finds it changed).
`attention_since` is the terminal's: flow never writes it. The control-room page paints the headers and folds
the same blocks (page version 2, republished on its own at the next card write).

## v0.115.0 — The live panel tells the plan, the progress and the close  ·  2026-11-11

**In short**
- **The panel shows the plan's steps as they are ticked**, in a feature's MR/PR and in a bug's fix. The rule to
  publish them existed; in practice it was followed in 8 of 64 build sessions. Now the panel is built from the
  ticks, and in Claude Code and Codex a hook rebuilds it whenever the plan, the work's record or the agent's
  notes change — nobody has to remember.
- **An MR/PR merged in the forge shows as done**, even when the work's record still says "in progress", and
  each open one says what it waits on: draft, pipeline, approvals, open threads (GitLab; GitHub has no thread
  count without another call).
- **A finished work says there is nothing left**, instead of freezing on its last phase; an abandoned one keeps
  only why it stopped.
- **Panels look the same whoever writes them**: the real time, the title without the ticket, a link on every
  line that names an MR/PR, sibling repos' MRs/PRs, the open review findings and follow-ups, and the fixed
  words in the work's language.

How: `npx flow-workflows panel` renders the panel from `meta.json`, the plan and (`--forge`) `gh`/`glab`; the
agent writes only `panel-input.json` — what is running, what comes next, what it asks. A terminal that paints
only what reaches it over its own channel gets the document through `panel.publish_cmd`, read only from a
git-ignored FLOW file. The plugin no longer names any terminal as the panel's reader.

## v0.114.0 — Control-room cards follow the work  ·  2026-11-05

**In short**
- **Every phase publishes again at each question and each answer.** A session could go through design, plan,
  build and review, answering four questions, while its card still said "design". The line every command
  carries now says when to publish, not only which words to use.
- **A MR/PR merged in the forge no longer leaves its card "waiting on you".** `/flow:work:daily` and
  `/flow:work:clean` already notice a merge done outside flow. Now they also bring that work's card up to date:
  the MR/PR done, and the card done once every MR/PR of the work has merged.

## v0.113.0 — The control room page keeps itself up to date  ·  2026-11-05

**In short**
- **A work that answered its question no longer stays red on the control room.** A page published by an older
  plugin painted a card as blocked whenever one of its lines carried a ✕, even a heads-up such as "the sibling
  repo will need the contract". The current page reads only the state the session writes.
- **Nobody has to republish the page by hand.** Once per session, before its first card write, flow compares
  the published page with the plugin's and republishes it when it is older. Cards and their data stay.
- **`/flow:init room` brings a page it reuses up to date**, and `/flow:doctor` says when a page is out of date.

The page carries its own version now, and the release preflight refuses a change to the page that does not
raise it.

## v0.112.0 — The control room sets itself up  ·  2026-11-04

**In short**
- **One command per repo: `/flow:init room`.** The first time, flow publishes your control room by itself. In
  every other repo it finds that same page among your artifacts and reuses it. Nobody types a path or a version.
- **`/flow:doctor` tells you when the room is off** and names the command that turns it on. It still changes
  nothing.
- **A repo with no flow configuration gets the full setup**, with the room offered at the end, so no repo is
  left with only half a configuration.
- **Plain `/flow:init` offers the room too**, as its last question, whenever Claude Code has the artifact tools.

Until now, turning the room on meant publishing the plugin's page by hand. That required knowing where the plugin
was installed and which version it was, then pasting the URL into each repo (#240).

## v0.111.0 — Every work of every repo on one page  ·  2026-11-04

**In short**
- **One page for all your consoles.** With `panel.artifact` set, each work also writes its live panel to its own
  card on a claude.ai artifact. The page shows every work of every repo, grouped by repo, and you can open it from
  any device.
- **Each card shows what the terminal shows**: the MR/PR train, what runs now, what comes next, and whether the
  work waits on you. It is a copy of what is on screen, never a version rebuilt from memory.
- **Off unless you turn it on.** The key belongs in `FLOW.claude.md`, because only an interactive Claude Code
  session has the artifact tools. Left empty, flow calls no artifact tool and nothing changes. Headless runs and
  other harnesses keep the terminal panel only.
- **It never stops a phase.** A card whose version moved on gets one retry. Any other failure (a wrong URL, a
  declined permission) turns the mirror off for the rest of the session, with one line at the next stop.
- **`doctor` checks it**: where the key came from, whether the tool is there, whether the page answers, and the
  permission rule that keeps every card update from asking.
- **Finished work leaves the page.** Archiving a work (`abandon`, `clean`, `ship`'s archive offer) deletes its
  card, and done cards older than a day fold into one line per repo.
- **The page ships with the plugin** as `examples/panel-artifact.html`. You publish it once and paste its URL into
  each repo.

Until now each panel lived in its own pane. Someone with several consoles across several repos had no single place
to see which work was running and which one was waiting on them (#237).

## v0.110.0 — A bug that a flow review read is counted against that review  ·  2026-11-04

**In short**
- **`bug:investigate` now asks whether a flow review read the commit it blames.**
  `npx flow-workflows escape <commit>` looks for the one reviewed work the commit belongs to and records it in the
  bug's work.
- **Only on evidence.** On a repo that merges, the commit must sit between where the reviewed branch left its base
  and what was reviewed. On a repo that squashes, its subject must carry the number of the reviewed MR/PR. Older
  history, or a commit two works could claim, is said and recorded nowhere.
- **`flow yield` prints `escapes: <n>` under each size**, with the works they came from. This shows what reviews at
  that size have already let through, next to what each pass found there.
- **The escape is counted per size, not per pass**, because every pass missed it.

The retirement rule weighed what a pass found against what it cost. It could not say what trimming the review would
let through. This is that count, and it closes #234.

## v0.109.0 — A review round records each finding once, and refuses names it does not know  ·  2026-11-04

**In short**
- **One row per finding, with every pass that raised it and what happened to it.** The outcomes are `fixed`, `open`,
  `rejected`, `discarded` and `deferred`. "Only this pass saw it" is now read straight off the row, and "acted on"
  means an outcome, not "no skeptic refuted it".
- **Each round records the passes it launched and how many agents each took, findings or not**, together with its
  tier and effective size. `flow yield` fills its agents column and counts the rounds a pass ran and found nothing.
- **`npx flow-workflows record-review --file <round.json>` is the only writer.** A pass name, severity or outcome
  outside its list is refused. The error names every bad value with the valid ones, and nothing is written. The
  review's Close calls it instead of editing `meta.json`, and `flow review --record` goes through the same check.
- **Rows recorded before this stay as they are.** `yield` reads both kinds.

Hand-written origins had drifted into about 65 spellings for 12 passes in six weeks, even though the review already
listed them, and some outcomes ended up in the severity field (#234).

## v0.108.0 — You can see which review passes still find what nothing else finds  ·  2026-11-04

**In short**
- **`npx flow-workflows yield [<repo>…]` counts every review your repos kept.** It reads live and archived works,
  in the checkout you run it from and in the main one, across as many repos as you name.
- **Per reviewer or pass, and per change size**, it shows the rounds it ran, the findings it raised, how many only
  it raised, how many of those were acted on, and the agents it took.
  Rows recorded so far carry no outcome and no agent count: for them "acted on" means "not refuted by a skeptic",
  the agents column shows `—`, and `yield` says so under its tables.
- **A verdict per row.** A pass that ran 20 rounds at a size without one finding of its own that was acted on is
  marked `retire at <size>`. Under 20 rounds, it says how many it has. XS and S count together, because the panel
  rarely runs below M.
- **Old spellings count as the pass they are.** `builtin`, `code-review`, `cli:tests` and `§5.5` were all written by
  hand. They are folded on read, and the output lists each spelling with what it was read as.
- **`flow cost` is back to spend only.** Its per-origin table moved to `yield`, where it spans works.

Every review has recorded which pass raised each finding since v0.66.0, but only one work at a time could be read.
So the rule "no finding of its own across twenty reviews, and the pass comes out" had nothing to count. On the
three repos using flow today that is 131 rounds and about 1 100 rows (#234).

## v0.107.0 — A red test outside the change gets fixed when flow can see why  ·  2026-11-03

**In short**
- **A red test the change did not touch is diagnosed before it is excused.** flow reads the test and the code it
  drives and names the cause: it counts timer ticks instead of checking the result, it depends on the order tests
  run in, it reads what another test left behind, or the code has a race.
- **A cause it can prove gets fixed in the same MR/PR.** The test keeps checking the same behaviour, by its result
  rather than its timing. It is never deleted, skipped, retried or loosened, and no timeout gets longer. The fix
  goes in its own commit, and the MR/PR description lists it under `## Also fixed`.
- **"Proved" means evidence.** The cause is named at `file:line`, and either a forced reproduction turns the test
  red on purpose or the fragility is plain in the assertion. A plausible guess is not acted on.
- **A CI failure pasted into a review no longer ends at "not reproduced".** `respond` and `green` diagnose it from
  the log. If they find the fragility, they fix it and push. If not, the reply says so and tells the person what to
  do next. An unattended run that changed nothing ends `blocked` with a reason starting `rerun CI:`.
- **When the cause is not found, the old path still applies**: the base exception, the flake record, or a rerun.
  Each test it leaves red now says what the person does next.

Until now, an unattended `validate` let a red test through when it was also red on the base or looked flaky. The
MR/PR went out red with the test under "Not verified — needs a human", even when the run could see why it failed.
In one case the test counted timer ticks, so a 180 ms stall failed it (#232).

## v0.106.0 — The knowledge a work learned ships in its own MR/PR  ·  2026-11-02

**In short**
- **Knowledge is approved with the MR/PR, and saved before its commit.** `feat:ship` lists the findings to save in
  the same preview as the title and description. Once you approve, it saves them and commits the files with the change.
  It no longer offers them after the push, when the MR/PR had already gone out without them.
- **With a worktree, the files land in the branch, not in the main checkout.** A knowledge tool writes where its
  session started, so flow now moves what it wrote into the work's worktree and leaves the main checkout as it found
  it. That covers `ship`, a bug's `postmortem` and the mid-work offer in `daily`.
- **A small bug saves its knowledge too.** An XS/S fix has no postmortem, so what `investigate`, `validate` and
  `review` staged was never saved. `bug:ship` now gathers it and ships it with the fix.
- **Knowledge left for later is not forgotten.** Postponed, failed or skipped by an unattended run, it is recorded in
  `meta.json` and offered again by the next `ship`. The files go onto the open branch, or into a knowledge-only MR/PR
  once the work has merged.
- **The staging is cleared when the work closes**, so `daily` stops offering findings that already shipped.

Until now, in a repo with `git.worktree: always`, every work's knowledge files ended up in the main checkout after
the push. Two works merged without them and needed a separate MR/PR just for the cards (#230, #167).

## v0.105.0 — A roadmap kept as tables: flow reads its dependencies and sees the rows the code already delivered  ·  2026-11-02

**In short**
- **A plan written as tables is a roadmap too.** A table whose header has a state column is read row by row:
  state, an optional note after `:`, the ticket and the dependencies, with the column roles read off the header in
  the file's language. `roadmap.columns` names them when the header is ambiguous. Checkbox lines work as before,
  and one file may mix both.
- **`roadmap.md` and `docs/roadmap.md` are found too.** The default lookup ignores letter case.
- **"Next" respects dependencies.** It is the first pending item whose dependencies are met, not the first pending
  one in the file. An item inherits its milestone's dependencies from an order table. `next` and `daily` say what is
  blocked and on what.
- **A milestone that states "Done when: …" in prose is closed only when the file says so.** flow never judges the
  criterion and never closes such a milestone itself. What depends on it waits, and the line says which criterion
  is unmarked.
- **Stale rows are flagged.** An item that is not done in the file but whose work is done is reported by `next`,
  `daily` and `resume`, with the evidence. The evidence comes from an archived work, every MR/PR of its work merged,
  or the tracker. The next `feat:ship` offers to correct it in its own MR/PR. Evidence from the forge alone is
  reported, never corrected.
- **`feat:ship` edits a row in two cells at most.** It changes the state word, keeps the team's note, and fills an
  empty ticket cell. It never touches another cell, another row or the alignment.

Until now §10 only counted checkbox lines in `ROADMAP.md`. A team that keeps its plan in tables got silence:
`next` could not say where the project stood, and `ship` marked nothing. Order was the only dependency, so a row
waiting on the one below it was proposed first. A merge that delivered a deliverable without updating its row
went unnoticed.

## v0.104.0 — A flaky test outside your change no longer blocks an unattended run  ·  2026-10-31

**In short**
- **A once-in-three red is measured again before it is blamed.** In `unattended`, a test that went red in one of
  HEAD's three suite runs and none of the base's, in a file the change does not touch and proving no acceptance
  criterion, is a suspect flake. When every red test is one, the whole suite runs five more times on HEAD.
- **Five clean runs → the run advances**, records `unattended:validate-flaky`, and the draft MR/PR lists each test
  under "Not verified — needs a human" with both sides' counts.
- **Anything red in those five, or any other red test → the repair rounds, as before.** Tests are never rerun alone,
  retried, skipped or loosened. Bug runs follow the same rule; no other mode changes.

Until now one red in three on HEAD against none on the base meant "this change made it". A test failing one time in
ten lands there about a quarter of the time, so runs spent their repair rounds on code that was not broken and then
blocked. With the five extra runs, that same test blocks about one run in ten.

## v0.103.0 — The project's roadmap: flow reads where you are and ticks off what ships  ·  2026-10-29

**In short**
- **A roadmap above the ticket.** Keep your plan as a markdown file of phases, milestones and
  checkbox tasks (`ROADMAP.md`, or any file you name in `roadmap.path`). flow reads it without being told.
- **`next`, `daily` and `resume` say where the project stands** — current phase, what is in
  progress and by which work, and the next item nobody has started. With nothing in flight, `next`
  proposes starting that item.
- **`feat:start` links the work to its item** — on its own when the ticket names it, by asking in
  `manual` otherwise.
- **`feat:ship` updates the roadmap inside the MR/PR**: the first one marks the item in progress, the
  one that completes the work ticks it off (and its milestone, once every child is done). The roadmap
  moves with the code and is reviewed with it. Intermediate MRs/PRs of a train never touch it, so
  stacked branches do not conflict on it.
- `roadmap.mark: never` keeps a team document read-only; `roadmap.path: none` turns it all off.

Until now a work's hierarchy stopped at the ticket and its MRs/PRs. A project built in phases kept its
plan in a markdown file that no command read unless told to, and nobody crossed anything off.

## v0.102.1 — From a worktree, flow finds the work it is in  ·  2026-10-29

**In short**
- **`next`, `daily` and `resume` see your works from inside a worktree.** Before, they said
  "nothing in flight" there, because the work folders only exist in the main checkout.
- **From the main checkout they say which worktree each work lives in**, so "where were we" is
  answered with a `cd`, not with silence.
- **Every phase finds its work the same way** — by branch, by any MR branch of a train, or by the
  worktree it was created in — the way the session-start header already did.

`.claude/work/` is git-ignored in most repos, so `start` writes it in the main checkout and it never
reaches a linked worktree. The session-start hook looked in both places; the commands looked only
where they stood. So the session opened with the right header and `next` contradicted it.

## v0.102.0 — A query that entered after the review still reaches the MR with its plan  ·  2026-10-28

**In short**
- **New queries and new tables get the performance comment too.** Before, only a *modified* query
  did: a new query ships with its plan on the branch (base row `new`), a new table with its DDL,
  its indexes and the plan of the queries that read it.
- **The review duels its own fixes.** A blocker fixed in the round, or a scope widened when a
  finding asked, that adds a query is tried on its plan before the review closes. "No queries
  touched" now means none in the candidate *and* none in the fixes.
- **Ship asks the re-review question on its own.** Code the reviewers never read is a separate
  question, never a line inside the MR/PR preview, and when that code adds a query or a schema
  object the question names it: shipping as it stands leaves it unmeasured, and says so.

A bug fix widened its scope after a review finding and added a query that checked who owned the
record. The review had already written "no queries touched", the query was judged by reading it,
and ship folded "these lines were only reviewed by me" into the MR preview — so no plan was ever
taken and no comment was posted.

## v0.101.0 — An approved study answers its own design questions too  ·  2026-10-25

**In short**
- **`after_study: recommended` now reaches `design`, `plan` and `investigate`** — once the work has
  crossed the door to code (`05-implementation.md` or `04-fix.md` exists) and building sent it back
  to the study. Before that door nothing changes: `--study` sets `handoff` at start, before anyone
  approved anything.
- **Still a person's call, in every phase the rule covers:** a recommended option that adds
  another repository or changes a sibling's contract, and one that writes a schema object
  `approved-schema.md` does not list. A `migration` question in `build`, `fix` or `review` for an
  unlisted object now stops — the recommended answer used to take it past hard gate 3.
- **A bundled challenge answer is judged response by response:** one that widens the work stops
  the whole question.
- **Answers given before `plan` wrote `mrs`** go into the draft MR/PR under `## Decided without
  asking` while no part is published yet.

A study approved with "take the recommended option" still stopped at every design question a gap
in the build sent it back to, and the answer — always the recommended one — came hours later on a
cold relaunch.

## v0.100.0 — An unattended split builds every part without waiting for merges  ·  2026-10-23

**In short**
- **`publish --part … --stack` when the orchestrator offers it.** `<cmd> ticket --json` saying
  `"stack": true` means the orchestrator can stack a split's parts: `ship` passes `--stack` with
  every part, and the next part no longer waits for the previous one to merge.
- **`/flow:work:run` routes `why = next`.** Nothing merged: the published parts stay `published`,
  `meta.json.base` becomes the part published last (or the umbrella), and the next startable MR/PR
  is built on it — a `published` dependency counts as met on this route only.
- **Without `stack` nothing changes:** the next part waits for `why = merged`, as before.

An unattended split used to stop after each part until a person merged it, so a split ticket left
to run overnight was one part long in the morning.

## v0.99.2 — A failure is called pre-existing only under the same load  ·  2026-10-22

**In short**
- **An unattended `validate` checks the base the way HEAD went red.** Same command: the whole
  suite when the whole suite failed, never the failing file alone.
- **A test red in the suite and green on its own runs three times on each side.** Each side's red
  count and that test's durations go in `07-validation.md`. Red on the base as often → pre-existing.
  Green on the base and red on HEAD even once → this diff made it.
- **The repair round then looks at what the diff adds under concurrency** — a lock, a pool, a timer,
  a background loop — never a longer timeout or a retry.

An unattended run spent its three repair rounds on a test it called pre-existing after one isolated
run on the base. In the whole suite the test passed every time on the base and failed on its branch,
almost three times slower: the run had added the failure itself.

## v0.99.1 — A part's merge that comes back no longer blocks the split  ·  2026-10-22

**In short**
- **`/flow:work:run` with `why = merged` and the merge already recorded goes on.** A run that
  recorded a part's merge and then stopped (a block, a crash) is relaunched with the same `merged`,
  since no part was published after it. It used to block with «nothing published»; it now takes
  the next startable MR/PR, or closes the work when none is left.
- **`/flow:feat:plan` knows a split's parts may not reach the default branch.** In `unattended`, an
  orchestrator may merge each part into a base of its own until the last one merges, so a part
  that waits for an earlier one to be *released or deployed* can never start. The plan merges the
  two, or drops the wait and leaves the check on a real release to a person on the MR/PR.

An unattended split stopped for good: its plan waited for a release of part 1, which only lived on
the split's own base, and every relaunch came back as a `merged` that was already recorded.

## v0.99.0 — After an approved study, an unattended run answers its own questions  ·  2026-10-22

**In short**
- **New key `autonomy.after_study: recommended`**, read only in `unattended`. Once the work holds a
  study a person approved — a study run approved with `why = start`, or a study handed off from
  elsewhere — a question in `build`, `fix`, `review`, `validate` or `ship` no longer ends the run:
  it takes the recommended option and goes on in the same turn.
- **Every question still reaches you, in the draft MR/PR.** Each one goes to `auto-answers.md` and
  from there into the body under `## Decided without asking`: the question, its options, the one
  taken checked. Disagree → ask for the change on the MR/PR.
- **Three cases still ask:** a question with no recommended option, a third high-findings round on
  the same MR/PR, and anything outside those five phases — the study itself, `respond` and `green`.
- Empty or `ask` → nothing changes.

An unattended build stopped on a question whose recommended option was the one the person would
have picked, and the answer came hours later — a relaunch that started cold, without the context or
the cache of the run that asked. With the study approved, the person had already decided what
mattered; the rest can wait for the MR/PR.

## v0.98.0 — One overview, and it knows what you merged  ·  2026-10-21

**In short**
- **`/flow:work:status` is gone; `/flow:work:daily` is the one overview.** Everything only `status`
  showed moved in: one block per open work (phase, MR/PR states, size against the estimate,
  measured cost), log against git on the current branch, orphaned branches and folders, residue.
  With forge and tracker unavailable it is still the full local picture.
- **An MR/PR merged outside flow no longer looks in progress.** `daily` asks the forge for the real
  state of every MR/PR a work recorded as open; merged or closed there → *merged on the forge, work
  still says in progress*, pointing at `/flow:work:clean` (last part) or `/flow:work:resume` (more
  parts planned). Read-only: `clean` still writes the verdict.
- **"You" is the authenticated account, never a name.** Tickets assigned to you come from
  `assignee = currentUser()` on Jira and `@me` on GitHub/GitLab; review threads compare your login
  to the author's username. `tracker.assignee` overrides it only as an exact id or email, and
  `{ASSIGNEE}` no longer falls back to `git.assignee` — a forge username is not a tracker account.
- **The Jira examples now run.** `start_cmd`, `done_cmd` and `abandon_cmd` use `--key`/`--status`/
  `--yes` and `--assignee`, the syntax `acli` accepts; the positional form they showed was refused.

Two developers sharing a first name ran `daily`, and one got the other's tickets: the tracker
query was left to the model, which matched by name. The same user had been using `status` to see
what was in flight after a busy day — it read only `meta.json`, so every MR merged on the forge
still showed as in progress until each work was resumed one by one.

## v0.97.2 — An update to an open MR/PR no longer declares a part  ·  2026-10-20

**In short**
- **Updating an MR/PR that is already open publishes without `--part/--of`.** `/flow:work:green`
  and `/flow:work:respond` used to repeat the part `ship` declared; an orchestrator may refuse a
  part on a run launched for a pipeline, a conflict or a review.
- **A refused closing order can be corrected once.** An order that exits ≠ 0 closed nothing: when
  its error names something the run wrote — an argument, a file, an uncommitted tree — the run
  fixes it and sends the same order again. A second refusal still ends the run.

A conflict run merged the base, got its suite green and then sent `publish --part 1 --of 2`; the
orchestrator refused the part, and the rule against a second closing order left the run nothing
to do but exit — the work was done and never handed over.

## v0.97.1 — Repair rounds go on while the red count drops  ·  2026-10-20

**In short**
- **An unattended run keeps repairing a red suite while it makes progress.** Each round must leave
  fewer tests red than the one before; three rounds at most per MR/PR.
- **It blocks as soon as a round does not lower the count**, or after a third round still red,
  naming the tests left and the count each round left.

The first run under v0.97.0 took 11 red tests down to 1 in its single round, then blocked on a
fixture the round's own fix had exposed. One round was too tight for a run that was converging;
the count is what tells converging from going in circles.

## v0.97.0 — An unattended run fixes a red suite once before it blocks  ·  2026-10-20

**In short**
- **A red suite at validate gets one repair round.** In an unattended run, each failing test
  becomes a step of the MR/PR's plan and the run goes back to build — or fix, for a bug — then
  through review and validate again, as a review's *Fix them* already did.
- **Only one.** Red a second time, the run blocks and names the tests still red.
- **Green is never bought.** A test reaches green by fixing the code, or by updating an assertion
  this MR/PR's own design changed. A test deleted, skipped or loosened in that round is a review
  blocker.
- **The base exception comes first.** Failures the base also has still advance, as before.
- **Build and fix now run the existing tests of what they changed** before closing. A test still
  asserting the old format turns red there, not a whole round later in validate.

An unattended run stopped with 2,683 tests green and 11 red, all of them work the agent could do:
an invalid name that answered 500, tests asserting the previous format, incomplete fixtures. The
validate row blocked on any red suite, while the same table blocked only on "a red suite it cannot
fix". Build ran only the tests it wrote, so fallout in other test files surfaced only at validate.
An unproven acceptance criterion still blocks. Closes #208.

## v0.96.0 — A schema approved with the study is not asked again at build  ·  2026-10-20

**In short**
- **A study that changes the schema now lists it, object by object.** The study summary — the one
  a handoff writes to the ticket and a study run sends to the orchestrator — gains
  `## Schema changes`: every table, column, index, constraint and data copy, by name, or `none`.
- **Approving the study approves that list.** The handoff push question offers **Push — schema
  approved**; a study run approved with `why = start` takes its list from the summary. Either way
  the approval is written to `approved-schema.md` in the work folder.
- **Build no longer asks for a migration that is on the list.** It writes it and records it. One
  more column, an index or a drop the list does not name is still the `migration` question, which
  now names only what lies beyond the list.
- **Applying a migration and the pre-deploy SQL are still asked.** The study approved what the
  schema becomes, not when a database changes.

An unattended build stopped before writing a migration the study had already designed in full and
a person had already approved, and the question repeated that design almost word for word. Nothing
recorded the approval in a form build could check. A study revision moves the approval aside with
the rest of the study, so a changed study is approved again. Closes #206.

## v0.95.1 — An unattended run waits for its tests instead of sleeping a guess  ·  2026-10-15

**In short**
- **In `unattended`, a wait happens in the turn.** A suite or a quality gate run in the background
  is waited on by a loop that ends when it finishes, with a deadline. No supervisor, and the turn
  does not end to be woken.
- **Never a fixed-length sleep.** Unattended runs were guessing one — seven minutes for a suite
  that took three — and losing up to half an hour per run.
- Nothing changes outside `unattended`.

The rule for waits told every run to hand the wait off and end the turn, trusting the harness to
wake it. A headless run cannot rely on that, so the model kept itself alive with a sleep of its
own choosing. flow-core §6.5 now says how an unattended run waits, the §2.1 table names the case,
and `validate` and `review` point to it where they launch something in the background. The
deadline reached with nothing back ends the run as `blocked`.

## v0.95.0 — One repo can study some works for handoff and build others here  ·  2026-10-15

**In short**
- **`--study` on `/flow:feat:start` and `/flow:bug:start`** makes a work a study for someone else to
  build: its last study phase hands it to `/flow:work:handoff`, as the key alone did until now.
- **Without the flag, a work is built here**, even in a repo with `git.handoff_branch` set. The key
  only says where a study is pushed.
- **Change in behaviour:** a repo that set the key to send every study off now passes `--study` on
  the works it hands off. Nothing changes in `unattended`.

The key was repo-wide, so a repo whose tickets are sometimes studied for a server and sometimes
built on the laptop had no way to say "build this one here": in `auto` every plan chained into the
handoff. The choice now belongs to the work. `start` records it as `meta.json.handoff`, and `design`,
`plan`, `investigate` and `resume` read the field instead of the key. `--study` with the key empty
says so in one line and goes on as a work built here.

## v0.94.1 — An unattended start with a study no longer stops because the container cannot fetch  ·  2026-10-14

**In short**
- **`/flow:work:run` on `start` takes the base the orchestrator left** when `git fetch origin <base>`
  fails, as `/flow:feat:build` already did. A container is given no git credentials, so that fetch
  could never succeed there, and every handed-off study stopped as `blocked` before building.
- Nothing changes on a laptop or outside `unattended`: the fetch still runs first, and a fetch that
  works still decides the base.

The catch-up of a study's branch with its base fetched `origin/<base>` and treated a failed fetch as
`blocked`, to avoid building on a stale ref. Under an orchestrator that ref is not stale: the
contract has it leave `origin/<base>` where the forge had it when the run was launched, and gives the
container no credentials to fetch with. The fetch is now best-effort; `origin/<base>` is used when it
resolves, the local `<base>` otherwise, and the run is `blocked` only when neither does.

## v0.94.0 — A repo commits the FLOW config for where flow runs, and whoever launches flow picks it  ·  2026-10-14

**In short**
- **A context layer.** Whoever launches flow sets `FLOW_CONTEXT=<name>` and `FLOW.<name>.md` is read
  between `FLOW.md` and the harness overlay, with the overlay's merge rules. The repo commits it, so
  what only makes sense on a server, in CI or under an orchestrator — how to drive the app in a
  container, a convention for unattended MRs/PRs — is versioned with the code and reaches no laptop
  that does not set the variable. No variable → nothing changes. The name is an ASCII letter or
  digit, then letters, digits, `-` or `_`, taken as written and never a harness name; anything
  else, and a variable naming a file that is not there, is named in the config line and never stops
  a run.
- **Each FLOW file is found on its own.** From a worktree, a file is read from the worktree, and
  from the main checkout only when that checkout does not track it — the git-ignored personal file
  a worktree never carries. This also fixes a silent miss: a git-ignored overlay beside a committed
  `FLOW.md` used to go unread from a worktree. A committed file the branch deleted is no longer
  borrowed from another branch.
- **`flow bundle` and `flow tier` say which layers they read**, and where: `FLOW.md (from <main>) +
  FLOW.ci.md [FLOW_CONTEXT=ci] + FLOW.claude.md`. Under `--rev`, a FLOW file the revision holds is
  read from it, so a frozen review reads frozen config too. A base that does not resolve still
  names the config it read.
- **`/flow:doctor` shows the active context**, the layer each value came from, the context files no
  variable selected (beside the overlay names, so a misspelled overlay is visible), and warns when
  an ignore rule — such as an older `FLOW.*.md` — would keep a context file out of git.
- **The setup advice ignores the personal files by name** (`/FLOW.md` and the six overlays), never
  `/FLOW.*.md`, which would hide a context file. Existing repos keep their rule until they change it;
  doctor points at it.
- **The phases read the variable safely**: the look step is a quoted `find` (a zsh glob with no
  match aborted the whole listing) and `printf %q` (a `\r` or a trailing space shows instead of
  passing as a clean name). A value from the context layer is a tracked file of the branch, never a
  quick config line written after the MR/PR.
- **A committed context file is code**: a branch can change what flow runs under it, as it can its
  Makefile. A runner that must not take that from a branch masks those keys in its overlay.

## v0.93.0 — A study says which tickets it is waiting for, so whoever builds it waits for them too  ·  2026-10-13

**In short**
- **`design` and `investigate` detect a dependency on another ticket** before their challenger runs:
  something the chosen solution needs that is not on the base this work builds from (fetched, not
  assumed) and that another ticket brings. A premise that holds whichever ticket merges first is
  listed as *not* a dependency, so nobody waits for it. Each one lands in a new
  `## Depends on other tickets` section and in `meta.json.ticket_deps` (`{ticket, why}`); `plan`
  appends what splitting reveals. It is not `mrs[].depends_on`, which still orders a work's own
  MRs/PRs.
- **`/flow:work:handoff` writes `Depends on #253`** into the ticket body, one line per dependency,
  after the `flow-study` block so a rewrite of the block leaves it alone. A line already there is not
  added again and none is ever removed; one a revised study dropped is named in the question.
  `Design in brief` lists each dependency with its why for the person approving the study.
- **An unattended study run tells the orchestrator**: its closing order becomes
  `<cmd> done --summary-file F --depends-on 253 …`, one flag per dependency, the `#` dropped.
  Each value is checked before anything is written; one that is not a plain identifier never
  reaches a command line — the run ends `blocked`, naming it. A ticket in another repo is written in
  the study for a person, not sent. What the orchestrator does with the flags is its call.
- **An approved study's branch catches up with its base**: on `why = start`, a work branch with no
  commit of its own is fast-forwarded to the current base, so a build that waited for its
  dependencies actually has them. A branch with commits is left alone.
- **A person building by hand is told too**: `build` and `fix` name the dependencies at the brief and
  ask to confirm the piece is on the work's branch. Flow never checks whether a dependency closed.
- **Orchestrators**: an orchestrator that rejects unknown flags on `done` must accept
  `--depends-on` before running this version; otherwise every study with a dependency loses its
  closing order.

## v0.92.0 — In an unattended review round, only what the ticket's owner accepts reaches the code  ·  2026-10-12

**In short**
- **`<cmd> events --json` comments may carry `owner`** — `true` for the ticket's owner, `false` for
  everyone else. The field is part of the review-events contract, not of any one orchestrator.
- **Once any comment carries it, only `owner: true` orders or accepts.** Every other comment is a
  proposal: `/flow:work:respond` implements it only when an owner comment accepts it — in the
  proposal's own thread, by naming it, or with a bare `ai:implement`, which accepts the whole round.
  A proposal the owner's words do not clearly name is not accepted.
- **Every proposal is still answered in its own thread**; one not implemented says the owner did not
  accept it. Saying so again in a later round does not trip the repeated-answer rule.
- **Owner mode sticks**: a work whose earlier round was in owner mode stays in it, so a round where
  only reviewers commented does not turn their comments back into orders. A later round may accept
  a proposal an earlier one left out.
- **No `owner` on any comment, and no earlier owner round** → exactly the previous behaviour.

## v0.91.0 — An unattended run resolves the conflicts with its base when the orchestrator launches it for them  ·  2026-10-11

**In short**
- **A new `why`: `conflict`.** An orchestrator that sees the run's open MR/PR conflict with its base
  launches it with `why = conflict`; `/flow:work:run` sends it to `/flow:work:green`. Before, an
  unattended `green` turned any conflict into `blocked` and the draft waited for a person.
- **`<cmd> events --json`** on such a run is `{"conflict": {"base", "base_sha"}}`, and the base is in
  the checkout as `origin/<base>` at that commit — the orchestrator brings it in, the run never
  fetches.
- **`green` merges, never rebases**, and resolves each conflict on its merits, exactly as §5.C
  already says (no `--ours`/`--theirs` wholesale, generated files regenerated, the full local gate
  after), then publishes. Integrating the base is recorded, not asked: the run was launched for it.
- **Two sides that want contradicting things are a product decision**: the merge is aborted and the
  run asks (`decision`). The answer re-enters `green`, which merges again from `origin/<base>`.
- On any other `why`, a conflict is still `blocked`.

## v0.90.0 — A query that changed reaches the MR with its plan, or with the admission that nobody measured it  ·  2026-10-07

**In short**
- **A modified query always leaves a performance comment**, measured or not. Before, a repo without
  `data.explain_cmd` closed the review with the query marked `ok` on the schema alone, the ship step
  saw "nothing measured" and posted nothing — so the reviewer could not tell a query that had been
  checked from one nobody looked at.
- **The comment sits on the query**: an inline thread on the changed lines of the diff, one per
  modified query, instead of a general note under the title. A general comment is only the fallback
  when the forge refuses the anchor.
- **Before and after, side by side**: plan (access, index, rows read), rows returned and time
  `min–max` on the merge base and on the branch; peak memory comes from the entry point that runs the
  query, through `quality.bench_cmd`. Missing pieces say `not measured (<reason>)` and which key
  would measure them.
- **The comment ends with the query and its read-only plan command**, ready to run on production or a
  replica; the answer goes in the thread.
- **A bare `ok` is gone for a modified query with no plan**: the review writes
  `ok (plan not measured)`.
- `docs/CONFIGURATION.md` now lists what the comment can say for each combination of `data.*` and
  `quality.bench_cmd`.

## v0.89.0 — An unattended run can stop at the end of the study, for a person to approve it  ·  2026-10-02

**In short**
- **An orchestrator can ask for the study alone.** A new `why`, `study`, runs start, design and plan
  (investigate for a bug) as any unattended run does, and stops where code would begin: `build` and
  `fix` ask the orchestrator first why the run exists, and a study run hands back a summary — what
  and why, criteria, design in brief, MR/PR plan, risks — with `done`. No code, no commit, no
  `publish`.
- **Approval is an ordinary `start`.** The orchestrator relaunches with `why = start` and the run
  builds from the approved study without studying it again.
- **A reply asking for changes redoes the study** with the reply as part of the ticket, and a new
  summary goes back. The earlier study is kept aside, never read as input, and a run that dies
  half-way is finished by the next launch.
- **Guards**: a study on a ticket that already has code, an approval while a newer study has no
  summary yet, and a study question answered as `answer` all end `blocked` instead of building.
- CI now fails when a `why` has no route or the stop moves past the point where code starts. Nothing
  changes outside `unattended`. Closes #191.

## v0.88.0 — A study made for handoff ends at the handoff, not at build  ·  2026-10-02

**In short**
- **With `git.handoff_branch` set, finishing a study leads to handing it off.** The plan, the design
  of a small task, a bug's investigation, an XS start — and `resume` — point at
  `/flow:work:handoff` instead of building here. In `manual` the question recommends **Hand off the
  study** and keeps **Build here** second; `guided` and `auto` go on to the handoff by themselves,
  whose push question is the only one added.
- **Pair the key with `autonomy.mode: auto`** and the whole study runs without launching each phase,
  stopping only on a real doubt or a serious design finding, up to the push.
- **A refused handoff names the way on**, building here included.
- Nothing changes on the server (`unattended`) nor in repos without the key. Closes #189.

## v0.87.0 — A finished study is handed off from the laptop, and summarised in its ticket  ·  2026-10-01

**In short**
- **`/flow:work:handoff` hands a study to whoever builds it elsewhere.** It pushes this work's
  folder, and nothing else, as a commit with no history to the branch `git.handoff_branch` names
  (e.g. `study/{TICKET}`). Your current branch, staged changes and other works are never touched,
  even when `.claude/work/` is git-ignored.
- **It refuses a study that cannot stand on its own** — its design or plan not closed, a question
  pending, a clarification open — and writes down first what this session decided but no file says.
- **It asks before the push, and never forces**: a branch that already exists is refused, with what
  to do next.
- **A summary for the ticket**, offered after the push: what and why, criteria, design in brief,
  MR/PR plan and risks, in a marked block that keeps the ticket's own text and is replaced on a
  second run. GitHub and GitLab out of the box; new key `tracker.edit_cmd`.
- Completes #186.

## v0.86.0 — An unattended run builds a study made on another machine  ·  2026-10-01

**In short**
- **A study restored on a server is built there, not redone.** When the orchestrator copies a work
  folder made on a laptop and launches `/flow:work:run` on the ticket's base branch, the run gives
  the work a branch of its own (`<number>-<slug>`, from that base) and goes straight to the next
  phase — `build` after a plan. It never designs or plans the ticket again.
- **A run relaunched after a crash goes back to its branch** instead of failing to find its work.
- **The next part of a split task finds its work** while the checkout stands on the umbrella branch.
- **It stops instead of guessing** when the checkout has uncommitted changes, or holds a branch with
  the work's name that the work never recorded.
- Nothing changes in `manual`, `guided` or `auto`. Part of #186.

## v0.85.1 — An unattended run reads the orchestrator's answers as agent-runner sends them  ·  2026-10-01

**In short**
- **A ticket whose tracker cannot tell feat from bug starts as a feature.** agent-runner sends
  `kind: null` in that case; `/flow:work:run` now reads it the same as a missing `kind`.
- **The PR title goes to the orchestrator as one line.** agent-runner refuses a title file with two
  lines; flow now says so where the run writes it.
- Nothing changes in `manual`, `guided` or `auto`. Follows #177.

## v0.85.0 — An unattended run answers its reviewers and fixes its own pipeline  ·  2026-10-01

**In short**
- **Review comments on a draft no longer stop an unattended run.** Relaunched with `why = review`,
  `/flow:work:run` hands the run to `/flow:work:respond`, which reads the threads from the
  orchestrator (`events --json`), answers each one through it (`reply --thread … --body-file …`),
  commits what was agreed and hands the work back with `publish` — or `done` when only replies were
  needed. It still never resolves a thread.
- **A red pipeline is fixed at the root, or named.** Relaunched with `why = pipeline`,
  `/flow:work:green` reads the failed jobs and their log tails from the orchestrator, fixes and
  verifies locally, and ends with `publish`. A flake, an infrastructure failure, a conflict, or
  anything that needs a rebase or a force-push ends `blocked` with the reason: reruns and the
  red-round limit belong to the orchestrator. Green-washing stays forbidden in every mode.
- **What only a person can settle is asked once, before anything is posted**: one question for
  every thread that needs a product decision or a call the recorded design does not make.
- Nothing changes in `manual`, `guided` or `auto`. Completes #177.

## v0.84.0 — An unattended run talks to its orchestrator through one command  ·  2026-10-01

**In short**
- **Whoever launches an unattended run now names one command, and flow talks to it through that
  command alone.** Set `autonomy.orchestrator_cmd` (for example `orch`): the run asks it why it was
  launched, reads the ticket and the answer from it, and ends with exactly one order — `ask` a
  question, `publish` the finished work, say it is `blocked`, or say it is `done`.
- **flow no longer pushes or opens MR/PRs in this mode, and needs no forge credentials.** When the
  work is ready it commits on its own branch and hands over a title and a body; the orchestrator
  pushes the branch and opens the draft. A split task says which part it is (`--part 2 --of 3`).
- **One entry for every run: `/flow:work:run`.** It starts a new feature or bug from the ticket the
  orchestrator serves, continues after an answer exactly where the run stopped, or builds the next
  part once the previous one merged. Review comments and red pipelines end the run as "not
  supported yet" until the next version.
- **The stop and answer files are gone** — `.claude/work/stop.json`, `.claude/work/answer.json`, the
  `running` mark, the person pickup and `autonomy.unattended_ship`. A pending question is recorded
  in `meta.json.pending`; every free text (question, options, title, body, reason) travels in a
  file, never on a command line, so a backtick in a ticket title cannot reach a shell.
- **`unattended` without `orchestrator_cmd` runs nothing** and says why; `/flow:doctor` flags it.
- The Codex/OpenCode smoke runner now judges the call log of a fake orchestrator
  (`script/tests/fixtures/fake-orchestrator.sh`) instead of the stop file.

Breaking for anyone running `unattended` on 0.82/0.83: add `orchestrator_cmd` and launch
`/flow:work:run`. Nothing changes in `manual`, `guided` or `auto`. Tracked in #177; makes #176 moot.

## v0.83.1 — Every unattended phase reads its stop-file rules whole  ·  2026-09-30

**In short**
- **An unattended phase no longer skips the `running` mark at its start.** On Codex, one run went
  through build, review and validate without writing `reason: "running"` to
  `.claude/work/stop.json`. It had read the shared rules in slices and stopped two lines short of
  that rule, so a crash in any of those phases would have looked like an old question instead of a
  crash.
- **Each feat and bug phase now opens by sending an unattended run to read §2.1 whole**, from its
  heading to the next section: the `running` write, the pending question and the runner's answer
  are all there. The line points at the rules and repeats none of them, so it cannot contradict
  them.
- The preflight keeps the line identical in all fourteen phases and first after the panel line.
  It fails if §2.1 loses its heading or one of the paragraphs the line sends the reader to.

Found by the Codex smoke run of #171; tracked in #180. Nothing changes outside `unattended`.

## v0.83.0 — A runner can answer, and the run goes on  ·  2026-09-29

**In short**
- **An unattended run that stopped on a question can now continue by itself.** Until now a question
  in `.claude/work/stop.json` could only be picked up by a person in their own session. Now a
  runner writes the answer to `.claude/work/answer.json` and relaunches the command the stop names;
  the run picks up where it stopped and does not ask again.
- **An answer only counts for its question, on its commit.** The stop carries an `id`, the commit
  it was asked on (`head`), the command to relaunch (`resume`) and where that command re-enters.
  The wrong id, a different commit, an option that was not offered or another command → nothing
  is applied, the question stays, and `answer_rejected` says which check failed.
- **Every named question can be answered this way**: a migration, serious review findings (*Fix them*
  goes back to build, *Accept and go on* continues and lists them in the MR/PR), shipping the draft,
  a product decision, doubts about the ticket, a design challenge. Nothing already written is
  worked out again: no second review of the same code, no new approach panel.
- **A question stop commits the run's work first**, so the runner can keep that exact commit until
  the answer comes. Keeping it between containers is the runner's job; flow still pushes nothing
  before `ship`.

Asked for in #170. Nothing changes for a person picking a question up in their own session.

## v0.82.1 — A red suite no longer ships because the run called it old  ·  2026-09-29

**In short**
- **An unattended `validate` could pass a red suite on its own judgement.** It decided the failures
  were "pre-existing", chained into `ship`, recorded nothing, and the draft MR/PR never said the suite
  was red.
- **Now that call is a measurement.** A red suite advances only when every failing test also fails,
  under the same name, on the base; none of them is in a file the diff touches; and none proves an
  acceptance criterion. Anything short of that ends the run `blocked`.
- **And it is visible.** The run records it in `meta.json`, `07-validation.md` names each test and
  the base it was checked on, and the MR/PR lists them under "Not verified — needs a human".

Reported in #172.

## v0.82.0 — Nobody at the terminal, and the run still gets somewhere  ·  2026-09-29

**In short**
- **A new autonomy mode, `unattended`, for runs nobody watches** — a script, a container, a headless
  CLI. It behaves like `auto` and never asks. Before, such a run stopped for good at the first hard
  gate: the brief, a serious review finding, `ship`, or any question left in prose for nobody.
- **It goes as far as it can without a person, and says exactly where it needs one.** The business
  brief is written down and travels in the MR/PR body. `ship` opens a **draft** MR/PR only with
  `autonomy.unattended_ship: draft` — never merged, never marked ready, never force-pushed. A
  migration, serious review findings, a product decision or a doubt about the ticket end the run with
  the question and its options in `.claude/work/stop.json`; a checkout or ticket the run cannot use
  ends it as `blocked`. Nothing that protects the repo is approved in silence.
- **A runner reads one file.** `.claude/work/stop.json` says `running` while a phase works (left
  behind = the run crashed), then `question`, `blocked` or `done` with the MR/PR. While a question is
  pending no new unattended run goes past it. A person picks the work up in their own session:
  `/flow:work:resume` shows the question, the next phase asks it first, and the file then says
  `picked_up`. Keep `unattended` in a FLOW file only the runner's environment reads.
- **One MR/PR per run**, and only when written by hand: `unattended` is never inferred from a
  headless harness, `/flow:init` does not offer it, and `manual`, `guided` and `auto` are unchanged.

Asked for in #168. Continuing a run automatically from an answer is not in this release.

## v0.81.0 — The review stopped contradicting itself  ·  2026-09-26

**In short**
- **The skeptic round and the coverage sweep open when they should.** Both now read the diff's
  effective size over the range the review froze at the start. Before, one counted "three"
  conditions out of four and measured against the target branch (the whole branch again on a second
  review), and the other gated on the size recorded at `start`.
- **The shared rules agree with the review on the panel.** A diff just over 150 lines is reviewed at
  `high`, and the project panel joins at 600 — `flow-core` said the panel came in at 150.
- **Deferred work has one list of states and kinds.** `flow-core` and the `meta.json` reference now
  both list `in_progress`, `logged`, `tooling` and `decision`.
- **Less history on every run.** The commands no longer tell the model what they were called before
  v0.53.0, the incidents behind a rule or which files were retired; each rule keeps its reason. Works
  still on the retired `brainstorm`/`diagnose` phases are no longer mapped on resume.

Found by running Anthropic's prompt-audit guide over `feat:review` and `flow-core` (#164).

## v0.80.0 — The advisors were arguing with themselves  ·  2026-09-25

**In short**
- **The design's approach panel is one round now, with no debate.** The L-only round in which each
  advisor attacked the others is gone: advisors on one base model share its blind spots, and a
  round of them critiquing each other converges on the most confident answer instead of finding a
  new one. The adversarial pass is the challenger that already attacks the chosen design.
- **`minimum` and `reuse` are one lens.** They kept proposing the same approach. The prior
  inventory now runs **before** the panel and every advisor reads it, so the smallest approach is
  built on what already exists without an agent spent going to look for it.
- **M runs two advisors (`minimum`, `reframe`), L or a sensitive surface adds `operations`** —
  down from three and four-plus-four.
- **Measured, not argued.** A new design bench (`evals/design-*`): a duplicate a neighbouring module
  already has, a ticket whose premise one setting answers, and an L change that puts a slow,
  outage-prone provider on the charge path. Before and after: 9 of 9 runs caught every trap in both;
  the three cases went from $17.66 to $13.85, and the L case from $2.89 to $1.78 per run.

## v0.79.0 — The reviewer that missed it was never told  ·  2026-09-23

**In short**
- **An agent that let something through gets a one-line lesson in its own file.** A panel reviewer
  that missed a finding in its category, a delegated agent whose code a finding landed in, a
  reviewer whose category a colleague's MR comment exposed — recorded as the flow sees it, offered
  when the work closes.
- **Only outside evidence counts.** Another pass, the built-in review or a human caught it; an agent
  grading itself is never the source.
- **It stays small**: one section per agent, no repeats (a rule the agent already had becomes an
  offer to turn it into a check), and a consolidation once it reaches `agents.lessons_max` (10).
- **Your agents are asked in every mode, with a backup first**; agents flow created itself are
  written directly in `guided`/`auto`. Plugin-installed agents and skills are never edited.
- **The review stops offering to fill agent roles**, finishing what v0.78.0 started.

Idea taken from Hermes Agent, which patches the skills it wrote and curates them so they do not
pile up. What flow does differently is the signal: Hermes reviews its own transcript and admits it
tends to think it did well; flow only learns when something outside the agent caught what it did
not. `agents.learn: off` turns it off.

## v0.78.0 — The specialist was installed; the flow asked for a generalist  ·  2026-09-23

**In short**
- **An empty agent role now goes to the installed agent that fits it.** The harness already lists
  your agents with what each is for; a role you left blank picks from that list, by role and by
  stack, and falls back to `general-purpose` only when nothing fits clearly.
- **`agents.selection: open` lets the model pick past the roles you named** — a better-fitting
  installed agent for a piece, or a specialist for a piece no role covers — recording each
  substitution in the phase artifact. Empty keeps your roles as orders.
- **With `open`, a missing specialist is created for the work** — an expert brief written for this
  stack and this piece, run on the general-purpose agent — and **offered for saving as a real agent
  when `ship` closes**, after the MR/PR and the knowledge save, only if it contributed something.
- **Flow stops offering to fill agent roles mid-phase**: they are optional overrides now, not gaps.
- **`build` may delegate on small works too**, when a specialist would clearly do a piece better,
  instead of only consulting one when blocked.

Left alone, a current model reads the agent list and hands a React component to the React expert.
Inside a flow command it could not: every empty role said `general-purpose`, so the command's text
overrode the judgement the harness was set up to use. The review roster is untouched — it runs as
defined in both modes — and the challengers and blinded checks stay generalists on purpose.

## v0.77.0 — The steps of the MR/PR you are on are on the panel  ·  2026-09-22

**In short**
- **The live panel shows the plan steps of the MR/PR being built**, indented under its entry in the
  train: finished, current and pending, updated as each one lands — on every harness that feeds the
  panel, not only on the one that has a task list.
- **A harness task list becomes an extra.** `build` and `fix` still seed it where it exists, but
  nothing depends on it, and `/flow:doctor` reports it as information rather than a warning.

v0.76.0 made the step list findable on Claude Code, where it only exists behind
`CLAUDE_CODE_ENABLE_TODO_TOOLS` and costs context in every session. The panel already had the words
for it (`done` · `current` · `pending`) and is fed the same way from Codex, OpenCode or zcode. The
ticks in the phase artifact stay the record; the panel and any task list follow them. Steps past three
on either side collapse into one line, so the block never takes more than five.

## v0.76.0 — The plan was written for a list the terminal was never given  ·  2026-09-22

**In short**
- **`build` and `fix` look for the task-list tool before they use it**, including the deferred list,
  and when there is none they tick the plan's steps in the phase artifact and say so once.
- **`/flow:doctor` reports whether a task-list tool is there**, and on Claude Code names the setting
  that brings it back.

Since v0.70.0 `build` writes a plan per MR/PR and seeds the terminal's step list from it. On 22
September the plan was written (`## Plan MR/PR #3`) and no list ever appeared: Claude Code withholds
its task tools from newer models unless `CLAUDE_CODE_ENABLE_TODO_TOOLS=true` is set, and when the
setting is on it lists them deferred. Either way the instruction named a tool that was not callable,
and it was skipped without a word — across three sessions, not one task call.

## v0.75.0 — The words the panel understands now travel with every command  ·  2026-09-22

**In short**
- **Every command carries the panel's vocabulary on its own opening lines**, so an agent whose shared
  rules were dropped by a context compaction keeps publishing a panel that can still be read.
- **The panel stops degrading in silence.** The reader discards a word it does not know without
  saying so, which is why the failure was invisible from the inside.
- **The release check pins every copy to one constant**: the sentence is built from the vocabulary
  so the two cannot disagree, a locally edited copy fails, a new command without the line fails, and
  a trigger that stops matching any file fails instead of going quietly green.

`flow-core` is read once per session. A compaction drops it, and from that moment the agent publishes
panels from memory — observed on 22 September: correct panels for thirty minutes, a compaction, then
four lines carrying the invented mark `doing`, and a panel that had become a paragraph of grey text
next to a pane whose panel was still laid out in full. Nobody was told, because an unknown word is
dropped by design.

The fix is one frozen sentence in all 24 command files, on the line after the one that loads the
skill — **not** at the points that order a publication: `build`, `review` and `validate` order none of
their own, and they are exactly the long phases where the failure was seen. `check_panel_reminder`
keeps the copies honest: every copy must be byte-identical to the constant, every file that loads the
skill must carry one — so the twenty-fifth command is caught the day it is added rather than by a
count nobody updated — and the check fails if its own trigger ever matches no file at all, which is
how a guard retires without telling anyone.

`docs/DESIGN.md` records the boundary this draws against the rule that removed eighteen hand copies of
a shared preamble: prose that can be reworded lives once; a closed enumeration may be repeated, if and
only if a check pins every copy to one constant.

## v0.74.0 — The thing you were asked to approve was the thing the terminal hid  ·  2026-09-22

**In short**
- **What a gate asks about now travels with the question** — the brief, the MR/PR body, the plan — so it is read in the prompt being answered instead of by opening the artifact in an editor.
- **Nothing runs between showing it and asking.** A tool call right after is what lets a terminal collapse that message into one line, and the line it collapses is exactly the one the user needed.
- Applied at the two briefs (`feat:build`, `bug:fix`) and at the MR/PR preview, the three gates that exist to catch scope before there is a diff to argue with.

The rule already said to print the brief and then ask. It never said what had to sit between them,
so a status line, a file write or a `git` call landed in the middle — and a chat UI that folds a
message once a tool call follows it turned a nine-line brief into "· summarized". What reached the
user was a one-line paraphrase above a Yes/No, and the honest way to answer it was to open
`05-implementation.md` and read the brief there, which is the cost the gate exists to avoid.

Where a harness's question cannot hold the content, it is printed as the **last** thing before
asking, with the tool calls already done.

## v0.73.0 — The panel kept asking what you had already answered  ·  2026-09-22

**In short**
- **An answered question now clears the panel at once.** The `Decision` line and the pane's claim on your attention go the moment the answer arrives — before the work resumes, not at the next stop.
- **Same for a blocker that lifted** and for a `wait` line whose MR/PR merged: the panel said "waiting for you" long after nothing was.
- **Every line that names an MR/PR carries its link** — the train, a blocker about somebody else's MR/PR, a `Now` about the open one — so the reader can paint `!10327` as something you can click. A number typed into the text is a number the reader cannot use.

A panel that still asks what you answered five minutes ago is worse than one that never asked: you
answered, and the screen says it did not land. The rule that produced it was honest — publish before
a stop, before a long stretch, at every close — and an answer is none of those three: it arrives
mid-turn, between two pieces of work, and the next publication was whenever the phase happened to
end. So the claim on the user outlived the question by an entire phase, and a tab whose card shows
the strongest claim among its panes kept flagging itself.

The link rule is the same failure in the other direction. `!10327` written into a line's text reads
correctly and does nothing; the field exists so the reader can shorten a URL and make it clickable,
and flow knows the URL — it is in `meta.json`. Where nothing recorded one, the number stays plain
text and the fix is to record it.

## v0.72.0 — The tools were there, under a name nobody looked for  ·  2026-09-22

**In short**
- **A session with the panel tools connected kept writing the file.** The rule named them `panel_set` / `panel_patch`, and a harness namespaces an MCP server's tools — so the agent looked for a name that exists nowhere and concluded, reasonably, that there was no panel.
- **Now the search is the rule**: once per session, in pre-flight, look for a tool whose name *ends* in `panel_set` — `mcp__panel__panel_set` on Claude Code, another prefix elsewhere.
- **A deferred tool is a tool that is there.** Listed by name with no schema, it reads as absent to anything that does not check that list; flow loads the three schemas and publishes.
- **The file is the answer only after that search comes back empty**, and `/flow:doctor` names the tools as they are actually called here.

v0.71.0 gave the panel a second transport and described it with the names the server declares.
Neither the plugin nor the agent reading it ever sees those: a harness prefixes them, and it may
hand them over as names alone, uncallable until their schemas are loaded. Both together are
indistinguishable from an absent server — and the fallback, "write the file exactly as before", is
the most obeyed sentence in the section. So the transport chosen itself was the file, every time,
on the one terminal that had the panel.

## v0.71.0 — The panel was a file because nothing better was listening  ·  2026-09-22

**In short**
- **The live panel is published to the terminal now, not written to disk**, wherever the terminal exposes `panel_set` / `panel_patch` / `panel_get`: the first publication claims the pane for the session, and every change after it is a patch carrying the one line that moved.
- **Nothing changes for anyone else.** The document is identical, so a harness without those tools keeps writing `.claude/work/<work>/panel.json`, overwritten whole with an honest `updated_at`, exactly as before.
- **`attention` says what the pane wants from you** — `wait`, `block`, `done`, or absent while simply working. The app never deduces it from a line, a tab's card shows the strongest claim among its panes, and an uncleared `wait` flags that tab for ever.
- **A `key` on every line that may change later** makes a patch addressable, and `panel_get` before publishing is now the rule after a compaction, a restart or a resumed work.
- **A stop can carry buttons.** `actions` paints up to eight, each sending literal text to this session's own prompt — so "Approve the design" answers without the user typing.
- **`/flow:doctor` says which transport this session gets**, in one line, and neither is a fault.

The panel was designed against a reader that polled a file, and every rule it carries came from that:
overwrite whole because a partial write is a lie, never patch because two writers cannot agree, a
timestamp in the document because the file cannot say when it arrived. None of that was the panel —
it was the file. The terminal that draws the panel now serves it over MCP, and while a pane is
claimed it does not read the file at all.

What the MCP buys is the line. A phase that moves `Now` from "unit suite" to "shipping #2" no longer
republishes the train, the title and the blockers to say it; it sends one op. The shape is published
once, with `panel_set`, and republished only when the shape itself changes — a new MR/PR train, a
different body. Either the whole op list applies or none of it does, so a patch is safe to send
without reading first, and a patch whose answer never arrived is safe to send again.

`attention` exists because the app must not guess. A `mark: "wait"` inside `lines` is body text: it
says a line is waiting, not that the pane is waiting on the person reading it. The claim is made at
the top level, deliberately, and clearing it is the writer's job — a tab that flags itself for ever
is worse than one that never flags at all.

## v0.70.0 — The plan each MR/PR was built from belonged to the feature  ·  2026-09-21

**In short**
- **`/flow:feat:build` §2.0ter plans the MR/PR it is about to build**: numbered steps, each with its file and the test that proves it, plus the point of no return and what is out of scope. Gated on the entry already in `meta.json.mrs` — `lines_est > 150` or `files_est > 5` — so a small MR/PR never pays for a planning round.
- **`/flow:bug:fix` §2.0bis gives the same shape to a fix of more than two steps**, and leads it with the bug flow's own rule: the regression test is a step, and it comes first when it can fail before the fix.
- **`TaskCreate` seeds from that plan** instead of the design's implementation order, which was written before `/flow:feat:plan` split anything and handed each MR/PR its siblings' steps.
- **A compaction gives the contract back.** The `SessionStart` hook reads the event's `source`, and on `compact` prints the brief and plan from `05-implementation.md` or `04-fix.md` instead of "where was I" — and never invites a resume of work that never stopped.
- **`manual`/`guided` stop on the plan with one question; `auto` prints it and builds.** No plan-mode primitive is used, so every harness gets the same step.

`03-design.md` writes its implementation plan before the delivery split exists, so its steps never
knew which MR/PR they would land in — and `build` seeded its task list from that same list all the
same. Between the business brief, which says what the user gets and never in which file, and the
first edit, there was nothing that named a path. On a large MR/PR the work was being discovered
while it was typed, and the record of it arrived afterwards.

The gate reuses numbers that were already there. `/flow:feat:plan` estimates `lines_est` and
`files_est` per MR/PR, `§2.3` already measures the real diff against them, and the same pair now
decides whether a plan is worth writing. A bug has no `mrs[]` to estimate against — and an M bug is
often three lines in a hard place — so there the trigger stays the one the fix flow already used,
more than two steps, and a fix that turns into a third step mid-way comes back and writes it then.

The order is the decision being asked about, which is why the plan stops for one. On a bug that is
sharpest: `validate` is what proves a fix and `review` refuses to run without it above size S, so a
plan that leaves the regression test until last puts the one step that can still refute the root
cause after everything has been built on it.

Keeping a plan in context is a separate problem from writing one, and it is the hook's, not the
phase's. Re-reading the plan at every checkpoint spends tokens on the turns that lost nothing;
`SessionStart` already ran after every compaction and answered with the wrong thing, so the cost
now falls only on the compactions that actually happen. What it prints is labelled as a record of
what was agreed rather than an instruction — a hook's stdout arrives as context, and a stale plan
read as an order outranks the decision that replaced it.

## v0.69.0 — Waiting on the pipeline was paid for at the main thread's price  ·  2026-09-21

**In short**
- **A wait is delegated now, not sat through.** A running pipeline, a deploy that has not landed and a suite measured in tens of minutes go to one supervisor subagent with an interval, a deadline and every terminal state; this thread ends its turn instead of polling.
- **What comes back is evidence, never a verdict** — failing job names, exit codes, the log tail, the run URL, the SHA it watched. Whether a red job is flaky, whether a threshold is close enough, whether the branch can merge is still decided on the main thread.
- **`models.supervisors`** names the model for it, falling back to `models.agents` and then to inheritance. An empty section behaves exactly as before, and the dispatch says in one line that the wait inherits this thread's model — an unattended wait is where an unpriced default runs longest.
- **Applied where the flow actually waits**: `/flow:work:green` §2.3 and its re-trigger, `/flow:work:watch` §1, both `validate` commands for a long suite, and both `ship` commands for the pipeline the push starts.
- **Delegating a wait is mechanics**, so it is on the never-ask list: `manual` still asks whatever the evidence turns out to call for, once it is back.

Every command that waited, waited on the thread holding the whole conversation. `green` offered to
poll a running pipeline every two or three minutes; `watch` polled for a deploy that had not landed
yet; `validate` ran the full suite in the background and stayed with it. None of that reads a diff
or weighs a finding — it reads `pending` — and each cycle resends the entire context to do it. A
forty-minute pipeline could cost more to watch than the diff cost to write, and the cost was
invisible because waiting looks like nothing happening.

The delegation is bounded on purpose. The brief names the exact run rather than "the CI", every
terminal state rather than the first red job, and a deadline after which the supervisor returns what
it has instead of waiting forever. It writes its evidence to a path before it replies, like every
other brief, so a report lost in transit is recoverable for the cost of one `ls`. And it counts
against `agents.budget_max` like any other subagent, relaunches included.

What it must never do is rule. Handing the judgement to whoever is cheapest to ask is how a pipeline
ends up declared green by a model that was hired to watch a clock — the machine version of the
green-washing `/flow:work:green` refuses in every autonomy mode. The supervisor reports; the triage,
the merge verdict and the decision to push stay exactly where they were.

Not every wait is worth a brief either: a suite that finishes in ninety seconds costs more to
delegate than to run, and anything the phase must react to mid-wait was never a wait — it is the
work.

## v0.68.0 — The block written to be pasted was the configuration  ·  2026-09-21

**In short**
- **A fenced block in a FLOW file is an example again.** `- key:` lines inside triple backticks (or tildes) are skipped by `bin/cli.mjs` and by flow-core §0, so the two resolve the same configuration. Until now they were read as the config they illustrate.
- **This was found in a live repo, not imagined.** `agents.exec_cmd` was set from the fenced example of a file whose prose argued, at length, that it was deliberately unset — so every review round took the one-shot path that prose warned against, and nothing anywhere said so.
- **`/flow:doctor` reports keys found inside a fence**, names the file and says what to do: move the line out to make it real, leave it to keep it an illustration.
- **`script/tests/flow-config.sh`** pins it — fenced values never leak, `~~~` and four-backtick blocks are fences, a closed fence does not swallow the keys after it. Every case fails against the old reader.
- **Two tests now actually run in CI**: the new one and `tier.sh`, which existed and was wired into nothing.

A `FLOW.md` is prose with keys in it, and that is the point of it: the keys are the contract, the
prose is why the value is what it is. What decides which is which is shape alone — a `- key:` line
under a `## section` — and shape is exactly what a documented example shares with the thing it
documents. `docs/CONFIGURATION.md` teaches keys in fenced blocks. The template's own comments do.
So does every real `FLOW.md` that explains an option before enabling it.

The repo where this surfaced had a Claude overlay with three paragraphs on why `agents.exec_cmd`
stays unset — cost against the panel that had been finding the defects — followed by a block
introduced with *"to try it once, add both blocks below and take them out again afterwards"*. The
block was live from the moment it was written: `exec_cmd` set, `quality.reviewers` masked with four
role descriptions instead of the four agents the base names. The file and its configuration said
opposite things, and both looked right.

Nothing warns about that class of mistake, because the file is valid and the round it produces is
green. So the reader changes: fenced regions are skipped, by the CLI and by the command pages that
read the file themselves, and `doctor` reports what it found in one — a reader who pasted a block
to enable it needs to be told why it does nothing, which is the mirror of the same problem.

## v0.67.0 — Every layer of the review was argued from judgement, and none was ever checked  ·  2026-09-21

**In short**
- **The review now has a bench.** `plugins/flow/evals/` runs `/flow:feat:review` over fixtures whose outcome is known before the review starts, and scores what came back: eight cases, five with a defect seeded at a known `file:line` the review has to raise, three with a clean diff where any blocker it reports is a false positive.
- **The seeded defects come from this repository's own history**, not from imagination — a value recorded after the mutation instead of before, a failing call reported as a clean result, a filter that drops the item it exists to carry, several writers on one shared key, a threshold that is code in one place and a literal in another. A defect we invent is a defect shaped like something we were already looking for.
- **Deterministic graders carry the score.** No judge model decides anything: a judge introduces the variance the bench exists to measure, and it changes the measuring stick exactly when the model changes. The `llm` grader is not used, and the two artifact checks that only the plugin can pass are marked as indicators outside the score, so the no-plugin arm stays comparable.
- **A difference inside the base's own range is not a difference.** `script/bench-compare.py` reads two runs, reports the **median** of each case rather than the mean the summary prints, and prints `—` for anything that lands inside the range the base's own runs spanned. A bench that reports every wobble as a regression is one everybody learns to ignore.
- **zcode is a harness the plugin knows.** It reads this same plugin package, so the commands were already there — but under names that collide with its built-ins, and resolving Claude Code's overlay. It now has its own `/flow:`-prefixed command set generated into the package, and `FLOW.zcode.md` is a recognised overlay everywhere, the CLI included.
- **Baselines are versioned and committed**, one per plugin version and model, under `evals/baselines/`. When a new model ships, the suite runs with `--model` and everything else frozen — which is the only way to find out that a layer which used to help has started costing turns.

Nothing in this repository could answer whether a change to `review` found more defects, fewer, or
the same ones more expensively. `script/check.py` proves the adapters match their sources byte for
byte and that a cited path exists; the hook tests pin behaviour that is deterministic by
construction. All of it checks **shape**, and the README already conceded half the gap — *"Cost
figures in these docs are estimates, not measurements"* — while saying nothing at all about the
other half.

That gap was not abstract. The completeness sweep, the data-access duel, the idiom audit, the
150/600/1500 thresholds, the sensitive-surface bump: every one of them was argued from judgement,
and every one is now remembered as conviction. v0.66.0 wrote down the rule for retiring a pass —
no exclusive surviving finding across twenty reviews and it comes out of the command — and there
was no way to run twenty comparable reviews to trigger it. The same release made the tier
computable and nothing could say whether the tier it computed was the right one. Both shipped
instrumentation with no bench to read it on.

**A case is a repository, not a prompt.** Each one scaffolds a small tree, a flow work parked at
`build`, and a branch whose diff has a known outcome; the flow CLI is installed into the fixture
from this checkout, so the round takes the CLI path and not its documented fallback. The prompt
opens with the literal `/flow:feat:review` and then states the task in plain words — both halves
are load-bearing. Inside an eval run the agent cannot invoke a plugin command on its own: asked in
prose to use the review command it reads files instead and never reaches it, so only a prompt that
*is* the command gets there. The plain-words half is what the no-plugin arm answers, which is what
makes `Δ` mean anything.

**Both kinds of case are mandatory**, and the second kind is the one that is easy to skip. Without
a clean diff in the suite the score rewards the noisiest review there is, and noise is what makes
people stop reading reviews at all. One of the three sits on a path `quality.sensitive_paths` names
and moves a log level and nothing else — which is the judgement §2.0 says a CLI cannot make, checked
for the first time.

The release preflight gains the checks that keep the bench runnable — every case has its scaffold,
its prompt and its graders, the prompt still opens with the command under test, and the suite still
holds both kinds. Running it is deliberately **not** wired into `publish.yml`: that workflow puts
the package on npm in minutes, and ten cases at three runs across two arms is sixty full agent
sessions. `.github/workflows/bench.yml` runs at the release and on demand, and says so plainly when
the repository has no credential for it rather than standing red.

**What the first run said**, recorded here because a bench whose first result is left out of the
notes is a bench nobody will believe later. 8 cases × 3 runs × 2 arms, 48 sessions, 52 minutes,
$47.27, threshold 0.5, the CLI's default model: every case at or above the threshold, suite score
0.96, and **mean Δ against the no-plugin arm of −0.04**. Seven of the eight cases scored 1.00 in
both arms; the eighth (`seeded-divergent-threshold`) scored 0.67 with the plugin and 1.00 without,
one run in three having missed it. The with-arm cost $1.57 and 4.5 minutes per run against $0.40
and 1.9 minutes — **3.9× for the same findings**.

The honest reading is about the fixtures before it is about the command, and the reason is
mechanical: every case is tagged `xs`, and **at XS the command runs the built-in `code-review`
alone** — no panel, and §3.5's sweep is M/L only. The layers this bench exists to judge did not run
once in those 48 sessions, so the two arms were doing nearly the same work. Eight single-file diffs
with a docstring stating the contract the code breaks is also a defect an unguided review finds,
which puts both arms on the ceiling, where a delta can only fall.

The second tier is written down rather than written: `deep` cases, M-sized, with a populated
reviewer roster, a defect split across files and its contract in `03-design.md`. They cost roughly
what they exercise, so the suite splits by tag and each tier keeps its own baseline.

Nothing is retired and no threshold moves here. The first run establishes the base; it does not
judge anything.

**zcode**, separately. It reads Claude-format plugin packages — `.zcode-plugin/plugin.json` first,
then `.claude-plugin/plugin.json` — and exposes the same primitives under the same names, so
installing flow from the marketplace worked on the first try and hid two things. A command is named
after its path with no plugin prefix, so the set arrived as `/feat:start`, `/next`, `/init` and
`/doctor` — the last two losing to zcode's own built-ins. And every `flow-workflows` call in the
pages carries `--harness claude`, which on zcode reads another product's overlay and reports, in the
pack's own header, that an overlay was read.

Both are fixed by generation, not by prose: `plugins/flow/zcode-commands/flow/**` is the same
generator's fifth target, the `flow/` folder is what makes zcode name them `/flow:feat:start`, and
the flag is substituted like it is for every other mirror. `FLOW.zcode.md` joins the overlay names
in flow-core, `init`, the template and the CLI — where an unknown `--harness` has always stopped
the run rather than silently reading the base. The plugin's own Claude pages still show up
unprefixed in zcode, so both the mirror's legend and the docs say to type the `/flow:` names.

## v0.66.0 — Every phase read a tree, and none of them could say which one  ·  2026-09-21

**In short**
- **A round that contains a writer is not one round.** An agent whose deliverable is files on disk now holds the working tree alone: readers still fan out freely, writers go one at a time, and the parent's own edits wait until the round is consolidated. `validate` runs its testing agent before the suite and the performance pass rather than beside them; a review round reads a tree that has stopped moving.
- **`ship` checks the checkout it did not push.** With `meta.json.worktree` set, the Close reads the main checkout's `git status` and names, in one line, anything sitting there — then offers once to carry it onto the branch. A configured tool that wrote to the wrong tree stops being invisible.
- **A review freezes what it is about to read.** `review` resolves one revision before it launches anything — `HEAD` over a clean tree, `git stash create` over a dirty one — and `flow bundle --rev` makes the pack that revision for every reader. The sha recorded at the end is the tree that was **read**, with the round's own fixes recorded separately as `fixed_sha`, so `ship` asks about them instead of reporting a match.
- **A re-review reads the delta, and is sized by it.** The previous `reviewed_sha` becomes the review's own base when it is an ancestor of the candidate. A 30-line delta on a 900-line branch stops being reviewed as the 900, and the two commands that already promised a scoped re-review now get one.
- **The implementation log names the commit of every step.** `05-implementation.md` gains a `## Steps` section — one line per step with its short sha, `—` when the step was not committed. The hot cut reads its cut point there and proposes a sha instead of a description.
- **The review tier is computed, not narrated.** `flow tier` resolves the depth from the config the round already reads — changed lines, effective size, the effort with and without the sensitive-surface bump, the ceilings, the within-10% flag, the `sensitive_paths` that matched — and §2.0 shrinks to the judgement a command cannot make.
- **A finding says which pass found it.** Dedup keeps every source rather than the first, `meta.json.review_findings[]` records them, and `flow cost` reports per origin how many findings each pass raised **alone** and how many of those survived verification. The rule for retiring a pass is written down before the data arrives.

Four failures with one shape: a phase read a tree, and nothing in the flow could say which tree
that was. Two of them came out of the same real run and could not be seen by reading the plugin;
the other two were visible on the page all along, in a sha written at the wrong moment.

**The tree had no owner.** `validate §2` launched its three pieces in parallel, and one of them
writes: the testing agent's deliverable is test files, saved as each is finished. The other two
read — the full suite, and the performance pass — and the main thread was editing alongside all of
them. One suite run came back red for a mutation belonging to another agent. A reviewer found a
source file changed without it being its doing, and had to run `git status` around each of its own
findings to know which were real. The commit taken at the end was clean by luck.

The fix is a rule in `flow-core §6` rather than a fix in `validate`, because the shape repeats
wherever a phase fans out: a writing agent is break, run, restore, and it composes with nothing
else looking at the same tree. Readers are unaffected and stay as parallel as they ever were —
which is most rounds. Writers are serialised or given a worktree of their own, and the readers sit
entirely before them or entirely after. `validate` now runs the testing agent first and alone, and
that ordering pays for itself twice: the suite that follows is the first thing that has ever
executed the tests the phase just added. `review` states the other half of the same rule — this
phase's own fixes land after the round is consolidated, never underneath reviewers still reading.
Ordering costs wall clock, the phase says so, and a reading nobody can trust costs the phase twice.

**The second tree was the one nobody looked at.** A work living in a worktree ran `ship §5` and
consolidated five knowledge cards through the configured `knowledge.save` tool. They were written
into the *main* checkout, which was standing on the base branch — not into the branch about to be
pushed. The MR went out without them, and the session noticed on its own and carried the files
across by hand.

The tool did nothing wrong: it is started once per session, resolves its store from the directory
it was started in, and its call takes no root, so nothing in the invocation could have corrected
it. flow is the only party that knows `meta.json.worktree` is set. So `ship` now has a §5.5 that
reads the main checkout's `git status --porcelain` before the Close, names any paths it finds as
what they are — in the main checkout, not in the branch that was pushed, and not necessarily put
there by this run — and offers once, in every autonomy mode, to copy them over, commit and push,
which updates the MR/PR that already exists. Leaving them is a legitimate answer and the Close
reports either way: a `ship` that silently repaired two checkouts is worse than one that named the
problem. `bug:ship` runs the same check, where it catches what `postmortem` consolidated one phase
earlier.

`knowledge.save` was merely the first tool to fall in; no key is special, and the check names none.
The one write flow does control was corrected at the source: the `KNOWLEDGE.md` fallback said "the
repo root", which `flow-core §0` defines as the main checkout's — correct for reading a git-ignored
config and exactly backwards for a tracked file, which belongs to the branch. It is written to the
checkout the phase is running in.

**The review recorded the tree it ended on, not the one it read.** `review`'s scope was the working
tree, and the only sha it wrote was `git rev-parse HEAD` at its Close — taken after the round had
applied its own fixes, which the README's own first-minute example advertises. So the tree the gate
remembers contains, by construction, code no reviewer read; `ship` compares that sha against `HEAD`,
finds the equality it was built to detect a delta in, and continues without a line. A round that
fixed findings without committing was worse still: two identical shas over two different trees.

`review §1.5` resolves the candidate before §2 launches anything — `git rev-parse HEAD` when the
tree is clean, `git stash create` when it is dirty (a real commit object holding the index and the
tracked tree, the checkout untouched, nothing to pop) — and anchors it at
`refs/flow/candidate/<TICKET>`, because an unreferenced object the `ship` gate can no longer resolve
is a gate that reports nothing. `flow bundle --rev` reads that revision for the diff *and* for the
file contents; getting only one of the two from the revision would hand a reviewer a diff of one
tree and the files of another, which looks right in both halves. Untracked files are in no revision
at all, so they are named rather than quietly missed, and `quality.static_analysis` still runs
against the checkout and says so. The Close then writes two fields, because they are two facts:
`reviewed_sha` is what was read, `fixed_sha` is `HEAD` after the round's own fixes or empty when it
made none. `ship` gained three cases it could not express before — `fixed_sha` set alongside an
equal sha is a mismatch, a dirty tree at either end is named instead of passed over, and a
`reviewed_sha` that no longer resolves is reported rather than read as "nothing wrong here".

**And the same sha, once it was trustworthy, had a second job.** `ship` offered *"re-review the
delta"* and `respond` promised a review *"scoped to this round's diff"* — and the command they both
call declared the opposite, reading the full branch and resolving its tier against the accumulated
total. That is the wasted-review failure §2.0 already names, arriving on the time axis instead of
the train axis: thirty new lines reviewed with the depth nine hundred lines earn. `review §1.5` now
takes the previous `reviewed_sha` as its base when it is non-empty and an ancestor of the candidate,
and `git.default_base` otherwise, saying which in one line. A first review has no `reviewed_sha` and
reads the branch exactly as before; `--full` forces that on demand. Two cases fall back and say why,
because a delta cannot see how it interacts with what was cleared before: it touches a file a
previous finding sat on, or it changes an external contract. The sensitive-surface bump never scales
away — twelve lines of an authorization check still get the panel.

**And the log of what was built named not one commit that built it.** `build` commits one WIP per
step in `guided`/`auto`, and nothing wrote down which commit belonged to which step:
`05-implementation.md` is the running log of the build and held no sha at all. So the hot cut asked
to *"identify a cut point: the last WIP commit where the piece is coherent"* — read off
`git log --oneline` and matched by the prose in `WIP <TICKET>: <step>` — the transfer that follows
it picked its commits the same way, and a delta-scoped review could say which lines were new but
not which step they came from. The step summary was already being written for every step; the sha
is the one identifier that makes the log line and the git history the same record. It is now a
`## Steps` section, one line each, written in every autonomy mode with no question, and a step that
was **not** committed gets its line too with `—` where the sha would be — the absence of a commit
is exactly what a reader of that log needs to see. The cut proposal names the sha it is cutting at.

**The budget was code and the tier was still prose.** `v0.65.0` moved most of a round into the CLI
— `bundle` assembles the material, `review` runs the panel, `cost` reads back what it spent, the
`budget_max`/`fanout_max` cap is applied in code. §2.0 did not move: 822 words, the longest section
of a 5 683-word file, instructing a model to measure `git diff --shortstat`, read a four-row table,
take the lower of that and `meta.json.size`, apply the bump, and flag a diff landing within 10%
under a threshold. Every step of it arithmetic, none of it judgement — and the real cost was not
the tokens. `06-review.md` recorded `Review tier: … per §2.0`, which is the tier the agent *said*
it derived: a round that eyeballed the diff and a round that measured it write a byte-identical
artifact, on the one number in the command that the section itself says carries an incentive.

`flow tier` prints it — changed lines over the reviewed range, diff size, `meta.json.size`,
effective size, the built-in effort with and without the bump, whether the panel runs, the resolved
ceilings, the within-10% flag, and which `quality.sensitive_paths` globs the diff matched with the
path that matched each. Copied verbatim into §8, the way `bundle --checks` copies static analysis
out. What it deliberately does **not** decide is what a command cannot see: whether a generic
category applies (auth, secrets, payments, personal data, a public contract, a schema change), and
whether a matched path is a control-flow change or observability only — a log level still gets the
review its size earned. The sensitive list stays the repo's; the CLI reads the key and carries no
idea of its own. No CLI or a non-zero exit falls back to the prose, kept in abbreviated form, with
`Review path` naming the fallback. Twenty-five cases in `script/tests/tier.sh` pin the table at its
boundaries — 150/151, 600/601, 1500/1501 — plus the lower-of-two rule, the misclassification note,
the two `review_depth` short circuits, and that `--rev` makes the tier belong to the same revision
the reviewers read.

**And a finding did not say which pass found it, so no pass could ever be retired.** Beyond the
built-in and the panel, a round runs four specialised passes — the completeness sweep, the
data-access duel, the double-blind contract verification, the idiom audit — around 1 800 words of
the command plus the agents each one launches. Every one was written after a real defect got
through. Not one could show it is still earning its cost, because a finding that reached
`## Blockers` had lost where it came from: one the built-in already had and one only the idiom
audit saw were written identically, and after dedup a finding three sources raised looked exactly
like a finding one source raised. The only available argument was an opinion, and opinions about
this converge on whoever spoke last.

Findings now carry an origin from §2.1 through to the artifact, **dedup keeps every source rather
than the first**, and `meta.json.review_findings[]` records `{round, origin, severity, file,
discarded_by_skeptic}` — machine-readable, no finding text, which stays in `06-review.md`.
`flow cost` reads them back per origin: how many findings each pass contributed, how many **only**
it raised, and how many of those survived §6. That last column is the one that decides anything.
The retirement rule is written down before the data arrives so it cannot be argued backwards later
— a pass with no exclusive surviving finding across twenty reviews comes out of the command. No
pass is removed or weakened here; this only makes their contribution visible.

## v0.65.0 — Every phase rediscovered the same context, and nobody knew what it cost  ·  2026-09-21

**In short**
- **A round gathers its material once.** `npx flow-workflows bundle` prints one context pack — worklist, diff, changed files, the repo's own analysis output, the work's handoff — instead of every reviewer paying to rediscover it. Two limits govern it, because how big a file is and how big its change is are different questions: a large file with a small edit keeps its diff.
- **The panel can run outside the agentic loop.** With `agents.exec_cmd` set, `npx flow-workflows review` runs one reviewer per role in **one turn each**, deduplicated — and that is what runs when the key is there, not one option among two.
- **What a phase spent is written down.** `meta.json.cost[]` records the figure the harness reported, `"not reported"` when it reported none and never an estimate; `flow cost`, `/flow:work:status` and the review artifact read it back.
- **A change can be run before it is tagged — and the candidate's own code is what runs.** Candidates publish under the `next` channel so `latest` never moves; the commands pin the CLI to the plugin's own version, so a candidate's commands can never be served by the previous release's CLI; and a session that has ended up with two copies of the plugin says so instead of running a mixture.
- **Two claims stopped being promises.** The preflight now refuses a line that *depends* on one ecosystem, and a test pins the four answer shapes the review CLI has to unwrap.

A phase costs turns times context. The API keeps no state, so ten calls spent finding out what
changed cost ten times the context they find — and `review` made that worse by construction: every
member of a panel ran its own `git diff`, opened the same files, and read the same code, paying for
that material once per agent. `bundle` gathers it for the whole round in a single call, and
`quality.static_analysis` — a key that until now only ran at the end — is copied into the pack
verbatim, so a reviewer no longer spends its turns hunting for what a linter already knew.

It knows nothing about any ecosystem, which is the constraint that decided its shape. Which paths to
leave out of the diff comes from the new `git.diff_exclude`; which command reports problems comes
from the existing `quality.static_analysis`; that command's output is copied out rather than parsed,
because parsing it is exactly what would tie the plugin to one toolchain. One size rule governs the
whole pack: a file over the limit is out of both the contents and the diff, and is named with its
size.

`agents.exec_cmd` is the other half. A reviewer that only has to read a pack and answer does not
need an agentic loop, and where the key is set the round now runs one non-interactive invocation per
role — any harness, any vendor, a script of your own — with the findings deduplicated in code rather
than by a model reading eight reports. It arrived as an alternative the panel *could* take, and a
real run showed what that costs: the familiar path wins every time, in silence. So it is the path
when the key is set, with three named ways back to the agentic panel, and the review artifact now
records which one ran — a round that skipped the CLI and one that used it read the same otherwise.

Cost stopped being a design argument and became a number. Every phase that can measure what it spent
appends one entry to `meta.json.cost[]`, and the two rules are what make the block worth having: a
harness that reports nothing is recorded as `"not reported"` rather than estimated, and a phase with
no entry measured nothing — absence is not zero. The `Cost:` line of a review, meanwhile, stopped
counting subagents: a headcount is not a bill, and saying so was cheaper than pretending otherwise.

None of this requires anything of an existing repo. An empty `agents.exec_cmd` is the default and
the agentic panel runs exactly as before; a `FLOW.md` written before any of these keys existed still
produces a pack; a work with no cost block simply has none. What a machine without node loses is the
saving, not the review — the CLI failing for any reason is a documented fallback to reading the diff
from git, and `/flow:doctor` now checks for that CLI so it is a line in a diagnosis rather than a
surprise mid-phase.

Finally, two things this repo asserted about itself and never checked. `check_no_stack_leak` reads
every line of the plugin and fails the ones that *depend* on a single ecosystem — naming several is
a detection table and passes, naming one is a leak — with three narrow exemptions and no exemption
at all under `bin/`. And a change to the flow can now be installed before it is tagged: an rc
publishes under `next`, `claude --plugin-dir` loads a branch over the release you use daily, and npm
serves a branch straight from git for the other harnesses.

The first candidate then proved that last sentence half-true, in the only way that counts — a real
work, driven end to end, on a real repo. Two things a page of prose could not have found. The
commands call the CLI unpinned, so an unpinned fetch resolves the channel a candidate deliberately
does not move: the candidate's own commands were served the **previous** release's CLI, `bundle` came
back *"Unknown command"*, and the round took the documented fallback — correctly, silently, for a
reason that had nothing to do with the machine. Every `flow-workflows` call now carries the plugin's
own version, and the preflight refuses a tree where the manifest, the npm package and `flow-core`
do not state the same number, because a pin is only worth having if the number it asks for was
published. And loading a branch over an installed copy leaves **two** plugins of the same name: the
session took its commands from the branch and its shared rules from the release, ran perfectly, and
recorded the wrong thing. `flow-core` now states which version it belongs to, so any session can
compare it against the plugin it is running and name both numbers at its first stop; `/flow:doctor`
checks it outright, and `RELEASING.md` says to disable the installed copy rather than rely on either.

What made all of this visible was the `Review path` line added above — a round that fell back and a
round that did not are one line apart in the artifact, and without that line this release would have
shipped believing its own notes.

The second candidate ran the whole flow again and the CLI worked, which is how the next three were
found — all of them in `bundle`, and all of them the kind that exit 0. **One size rule governed both
the contents and the diff**, so a 1 MB source file with a 40-line edit lost its diff entirely: the
pack carried 458 of 974 changed lines and its worklist, counted after the rule, agreed. There are
two limits now — `--max-file-bytes` decides what is too big to print in full, `--max-diff-lines`
what is too big to read as a diff — the worklist always counts the whole change, and anything held
back is named there rather than at the end, before the diff it is missing from. **`FLOW.md` was read
from wherever the command ran**, and with `git.worktree` set that is a worktree, where a git-ignored
config does not exist: every key resolved to its fallback and nothing said so, which is
indistinguishable from a repo that has no configuration. Both the CLI and flow-core §0 now fall back
to the main checkout, which `--git-common-dir` locates from anywhere. And **a quoted value kept its
quotes**, so the `- '*.lock'` the template itself documents became a pathspec matching a filename
with quotes in it — `git.diff_exclude` excluded nothing for anyone who copied the example.

The third candidate then found the one that had been hiding behind them. A harness overlay —
`FLOW.claude.md` and its siblings, where a model id belongs so it never reaches another harness —
**was never read**. Not once, in two full runs, on two different models: both read the base file in
full and neither went looking for the overlay beside it, so the models it set were silently the
defaults and both artifacts reported the keys as *unset* — which is exactly what a repo that never
set them reports. The instruction to merge an overlay has always been there; what was missing was
anything that made a phase **look**. Every command, and every artifact they write, calls the
effective configuration "`FLOW.md`", and that is a real file, so reading it and stopping feels
finished. Step 0 now begins by listing `FLOW*.md` — one call, not optional — every printed value
carries the file it came from, and `bundle` states in its header which files the run read, so an
overlay that was never opened is a line in the pack instead of nothing at all.

The fourth candidate confirmed all of that — the overlay was read, the models went where the
overlay sent them, the pack carried the whole change and the review quoted it by line — and then
found that **the header announcing which config files were read was itself blind to the overlay**.
`bundle` merges one only when told which harness is running, nothing on any command page told it,
and so every pack ever printed said `Config read: FLOW.md`: the exact sentence a repo with no
overlay prints. Worse one level down, `flow review` resolves `agents.exec_cmd` from the same
config — a key that belongs in an overlay, and that the template documents there — so the CLI
panel would have refused to start with *"`agents.exec_cmd` is empty in FLOW.md"* about a file it
had never opened. Every `flow-workflows` call a command writes now names its harness, the
generator substitutes each mirror's own, the preflight fails a call that omits it, a misspelled
name stops the run instead of silently reading nothing, and a pack that had no harness to work
with says which overlay went unread.

**A round of advisors also went quiet and was paid for twice.** Four subagents finished, their
answers arrived as notifications after the parent had moved on, and from where the parent stood
that is indistinguishable from four agents with nothing to say — so the round was relaunched, a
third of `agents.budget_max` spent on work already done. Fan-out briefs now name a file each agent
writes **before** it replies. The reply is still what the parent reads — it is in context already,
and re-opening its file would pay for the same words twice; the folder is where the round
*survives*, consulted for one thing only: an `ls` before a silent agent is written off. That one
call separates a round that was lost from a round that was never done, and only the second is worth
another agent.

The first real run of the CLI panel — the half of this release nothing had exercised — found the
last one, and it is the worktree bug again in the place nobody looked. **`.claude/work` is
git-ignored exactly like the FLOW files**, so a phase running in a worktree does not have it
either: `bundle` silently dropped the `## Work` section it advertises, sending every reviewer a
pack with no handoff and no `meta.json`, and `review --record` wrote the figure nowhere and exited
0 — which is indistinguishable from a harness that reported no cost. The work folder now resolves
the way the config does: here first, the main checkout otherwise.

That same run is the argument for the whole release. Four one-shot reviewers, four and a half
minutes, **$4.24 measured** over a 1 360-line diff, and they found a major regression the agentic
panel had missed on the same branch: `Option<&RawValue>` collapses a JSON `null` into "key absent",
so a reply that carried an explicit null lost the distinction the code around it documents. Not
found by reading the plugin — found by running it.

None of the seven could be seen from the repo, and none of them failed. That is the argument for
driving a candidate through a real work rather than reading it: the run that found them is also the
one whose review then read the diff from git and caught five blocking defects anyway, because the
fallback is a real path and not an apology.

## v0.64.0 — Announcing the next step was how the run ended  ·  2026-09-16

**In short**
- **A phase that chains no longer reports.** In `guided`/`auto` the turn opens with the call that starts the next command; the summary it used to print goes to the phase artifact.
- **`I need: nothing, continuing with X` is gone.** That line now names the decision or action being waited on — nothing else.
- **Progress lines belong to `panel.json`** (`Now`, `Next`): whoever is watching sees the run advance without it costing a turn or a stop.
- **Nothing changes for `manual`, for blockers, or for `ship`** — those are real stops and still open with the full header.

The stop header exists because the user comes back to a screen they walked away from. It is the
shape of a goodbye — ticket, plan, what just finished, what is needed — and a model that has just
written a goodbye stops. That is what `"nothing, continuing with X"` asked for: render the
farewell, then keep working. In practice the run ended there, having just promised it would not,
and the user found a pane sitting idle under a sentence saying it was busy.

The promise was not merely unlikely, it was unkeepable on some harnesses. A turn ends when the
model emits text with no tool call behind it: emitting the text *is* handing control back. Claude
Code allows text and a tool call in the same message, so there the failure is a habit; on an
OpenAI-shaped API, where a message carrying content and no `tool_calls` is terminal by
construction, there was never a way for the sentence to come true.

So the contract is now ordered rather than intended. `flow-core §3` opens by defining a stop — a
question, a hard gate, the end of the flow — and says that everything else, however much has just
finished, is not one. When the next command runs anyway, the continuing call goes **first** and no
report precedes it. `feat:start`, `feat:build`, `feat:review` and `bug:fix` say the same at their
own `## Close`, where the temptation actually lives, and `feat:review`'s `Cost:` line travels to
the stop the run does reach instead of being announced at a juncture that is not one.

## v0.63.0 — A file collected everything nobody was going to do  ·  2026-09-16

**In short**
- **`docs/DEBT.md` is gone.** `ship` no longer writes a debt log, and `tracker.debt_log` is no longer a FLOW.md key.
- **Nothing is lost**: what used to be copied there already lived — and still lives — in the work's own `meta.json` and in the artifact section that explains it in context.
- **`tooling` gaps behave exactly as before**: recorded when a phase notices them, never a question, never a tracker issue. Only the file at the end disappeared.
- **Existing `DEBT.md` files are yours to keep or delete.** Nothing reads them, and nothing will delete them for you.

The debt log was meant for the findings that are real and nobody's next task — a test that does not
bind, a lint floor with slack in it, prose that drifted from the code. Sending those to the tracker
buries the product's actual defects, so they went to a versioned Markdown file instead, one per
repo, appended to at every ship.

No command ever read it. `status`, `daily` and `next` excluded `logged` entries deliberately, which
is the whole file. And every line in it duplicated a record the work already keeps for ever: the
`followups[]` row in `meta.json` and the artifact section beside it, both of which survive
archiving. So the file only ever grew, was never triaged, and told a reader arriving at it nothing
the work folder did not already say.

A note nobody reads is not a lighter obligation than a ticket. It is the same obligation with the
reader removed — and a repo that accumulates those is worse off than one that admitted the finding
was not worth anyone's time. `logged` is now what it always was in practice: a status meaning *this
was seen, judged, and is not going any further*.

## v0.62.0 — Three harnesses could be installed but never updated  ·  2026-09-16

**In short**
- **`npx flow-workflows install opencode`** — one command, nothing to clone. Same for `gemini`, `hermes` and `codex`.
- **Updating is that same line again**: it sweeps the previous version's files before copying, so a command dropped upstream stops being invocable instead of lingering for ever.
- **`npx flow-workflows check`** answers the question nobody could answer before — what your harnesses actually run, versus the newest release.
- **Claude Code and Codex are unchanged**: they have their own marketplaces, and `npx flow-workflows install claude` just prints the two marketplace lines rather than pretending npm is the way.
- **Two installers, verified identical**: `bin/cli.mjs` for npx, `adapters/install.sh` for a clone. The preflight installs every harness both ways into throwaway `HOME`s and fails if the trees differ by one byte.

Until now the honest answer to "how does an opencode user update flow?" was: clone the repo, `git
pull`, re-run `adapters/install.sh`, and remember to do it — the word *update* did not appear once
in the adapter documentation. Claude Code has a marketplace and a hook that tells you a new version
landed; Codex has its own. The other three had first-class installation and no updating at all.

opencode has no registry for commands — they are markdown files in `~/.config/opencode/commands/`,
and nothing distributes them. So the distribution cannot come from the harness; it has to come from
here. npm is the one channel all three already have: Node is a given, `npx` needs no install step,
and the package carries the adapters plus the three plugin files the installer reads.

The install now also copies this harness's **config fragment** and **`FLOW.template.md`** into
`~/.claude/flow/`, rather than printing a path into the package. Under `npx` that directory is
deleted the moment the command returns, so every path it used to print would have been dead on
arrival.

Two implementations of one installer is a drift risk, and the repo's answer to drift is mechanical:
`adapter-smoke.py` runs both against throwaway `HOME`s and compares the resulting trees file by
file and hash by hash. `package.json` is generated by `adapter-build.py` from the plugin manifest,
so the published version cannot lag behind the plugin's.

## v0.61.0 — An artifact named a command the next agent did not have  ·  2026-09-16

**In short**
- **Artifacts now name the phase, never the command** — `validate`, `review`, `ship #2`, not the invocation that runs them. A work folder outlives the session that wrote it, and the agent that resumes it may not be the one that started it.
- **The bug was silent and cross-harness**: a work started in Claude Code wrote `/flow:feat:review` into `06-review.md` and `panel.json`; resumed from opencode, Codex, Gemini or Hermes, the handoff dictated a command that does not exist there — each has its own prefix.
- **Five templates fixed** — the `## Next step` block of `06-review.md`, two `01-context.md` headings, the `Next` line of the `panel.json` example in `work:resume`, and the `Proof` note inside `03-design.md`.
- **The real cause was the absence of a rule, not a bad template**: flow-core §5 already described the handoff in neutral terms and never asked for a command — the agent filled that neutral slot with one on its own. §5 now says so explicitly, for every artifact.
- **The prose you *say* at a stop is untouched** — the generator already rewrites it to each harness's prefix. Only what gets written to disk changed.

The handoff between phases is the one piece of a work that is read by whoever comes next, and until
now it quietly assumed that whoever comes next is Claude Code. It is not: the same work folder is
read by five harnesses, and `/flow:feat:review` is `/flow-feat-review` on opencode and Hermes,
`$flow-feat-review` on Codex, `$flow:feat-review` in the Codex package. An artifact that spells out
the invocation hands the next agent an instruction it cannot follow — and because the text looks
authoritative, the agent repeats it to the user rather than translating it.

The fix has two halves. The five templates that prescribed a literal command no longer do. And
flow-core §5 carries the rule the templates were missing: **name the phase, never the command**,
across `00-summary.md`, `panel.json`'s `Next` line and every numbered artifact. The second half is
the one that matters — the summary contract was already neutral, which is why the templates alone
never explained the volume of command names found in real work folders.

Nothing about how a stop *reads* changes. The generator rewrites spoken prose per harness and
always did; this is only about what survives on disk.

## v0.60.0 — A small change could rest on a belief nobody had checked  ·  2026-09-15

**In short**
- **`/flow:feat:build` and `/flow:bug:fix` now spend one skeptic on the premise the change depends on** — at **any size, XS included**, once per MR/PR, read-only and refute-by-default. A category, like the query duel, not a depth tier.
- **Four conditions, or it is a doubt**: the code depends on it · it lives outside this diff · nothing in the diff or the artifacts verifies it · being wrong costs data, money, a silent wrong result or a security hole. Short of all four it is recorded as an assumption and gets no agent.
- **Unsettled stays unsettled.** Refuted sends the brief or the design back; a premise the skeptic cannot close is written into the artifact and named in the stop, never promoted to an assumption by prose.
- **Size is a route, never a target** (flow-core §9): no estimate and no review threshold is ever met by deleting a comment, a test or a blank line, compressing readable code, or cutting mid-change.
- **The review says when the diff landed just under the line.** Within 10% below the threshold that set its tier, `06-review.md` says so — one line, no tier change, so the new rule is checkable rather than merely stated.

Two gaps, and the same cause behind both: the number that tells the flow how much apparatus a change
deserves.

**A premise nobody contrasted.** `/flow:feat:design §6` interrogates the beliefs a plan rests on —
and XS never runs `design`. The skeptic round at the end of `review` does not cover it either: it
refutes findings that were *already reported*, and its gate needs M/L plus a diff over 150 lines plus
four ambiguous findings. So the one thing left unchallenged was the belief a small change depended
on. The upstream always normalises the address. The webhook never retries. That column is never null
in practice. Each is a sentence, each is load-bearing, and none of them gets safer for having a short
diff around it — the cheapness of the change is precisely what closed every gate flow had.

So `build` and `fix` get one round, and it is deliberately narrow. Four conditions must hold together
before an agent is spent, because a phase that challenges every uncertainty is a phase that stops
building. Fewer than four is a doubt: it goes under "Premises the change depends on" in the
implementation log as the assumption it is, which is all it was. And the rule that makes the round
worth running is the query duel's: **no number, no win**. A premise the skeptic cannot settle is
recorded as open, carried into the stop in the language of what breaks if it is false, and read by
`review` from the log — arriving there named instead of as a surprise. In a bug the premise is usually
the root cause itself, so `fix` sends a refuted one back to `/flow:bug:investigate` rather than
layering a second patch on the first; `validate` is about to write a regression test against exactly
that assumption.

**A number with an incentive on it.** `review` scales to the diff in front of it, on the lower of the
recorded size and the diff's own — the single largest saving the review has, and the reason a 41-line
MR/PR in an L-sized train is no longer reviewed as an L. But it also means a diff of 148 lines is
reviewed at `medium` with no project panel and with the skeptic gate closed, while one of 160 gets the
panel. An agent can land under that line by deleting a comment, dropping a test, collapsing blank
lines, compressing three readable statements into one, or cutting where the piece is not coherent.
Every one of those makes the *diff* smaller without making the *change* smaller, so the review that
arrives is the one a different, smaller change had earned. Nothing in the plugin forbade it.

Now one clause does, written once in flow-core and referenced from the three places that create the
pressure: where `lines_est` is defined, where the thermometer fires, and where the diff size selects
the tier. The honest moves were already there and are unchanged — a coherent cut, or "continue and
record the overrun" when the cut would be artificial. What is new is that a rule nobody can check is a
wish, so the review states in one line when the measured diff landed within 10% under the threshold
that set its tier. It is not an accusation and it changes no tier; it is the one place a reader can see
that the review they are holding was selected by a number. The same clause travels into delegated
briefs, because an agent optimising for a size nobody told it was advisory returns tidier, shorter,
worse code — and returns it looking finished.

Both halves are prior art from outside this repo: the ODD proposal in
[`Gentleman-Programming/gentle-ai#4607`](https://github.com/Gentleman-Programming/gentle-ai/issues/4607)
argues for a single independent challenge of a high-consequence assumption with no size exemption, and
for an advisory size that is never an acceptance gate — with the explicit list of what an agent must
not do to meet a number. The reasoning is theirs; what flow adds is a phase to hang it on and an
artifact that shows afterwards whether it happened.

## v0.59.0 — Your repo decides what counts as sensitive code  ·  2026-09-15

**In short**
- **`quality.sensitive_paths` is new**: path globs your repo declares sensitive. A diff touching one raises the review a tier and forces the panel, whatever its size.
- **It is additive.** The six generic categories (auth, secrets, payments/billing, personal data, public contracts, schema changes) always apply; this key widens them. Declaring your own surfaces never costs you the ones you did not think about, and a repo that adds nothing behaves exactly as before.
- **Use it for what is sensitive in your repo and nowhere in that list**: an internal event or message contract consumers depend on, a pricing or entitlement table, a consent flow, a feature-flag resolver.
- **A sensitive path is no longer automatically a sensitive diff.** The bump asks what the change *does*: control flow, or the data reaching a person, a charge or a stored record. A change that moves observability alone — log level, channel, message text, a metric, a comment — gets the review its size already earned.
- **Both `/flow:feat:review` and `/flow:bug:review`** read the key and record which of the two a diff was.

Deciding which surfaces carry risk was the last judgement `review` still made on your behalf, and it
made it from a fixed list written into the command. That list is not wrong — it is just generic, and
generic resolves at the wrong grain: it asks whether a file lives somewhere risky, never whether the
change does anything risky there. A module named after money is not the same as the lines that move
it, and only the repo knows which of its paths are which.

So the question splits in two, and each half goes where it can be answered. **Which paths** is the
repo's, and now lives in `FLOW.md` next to `test:` and `agents.architecture:` — the other judgements
that were never the plugin's to make. **Which diffs** stays here, because it is a statement about
diffs and not about domains: a new guard, a new `catch`, a changed condition, a changed value or a
changed contract buys the bump; moving a log line from one channel to another does not. A mixed diff
is not observability-only, so it bumps.

That second half is why the key adds instead of replacing. A list that replaced the categories would
make every repo re-derive auth, secrets and schema changes to keep them, and the first repo to forget
one would lose it silently — paying for precision it could get for free, because the precision comes
from reading the diff, not from a shorter list. Widening is the job nobody else can do: only your repo
knows that its event contracts, its pricing table or its consent flow carry the same weight.

Queries are the one thing that does not belong in the key. §3.6 already duels every query a diff adds
or modifies, at every size, sensitive or not — a path glob would buy a second opinion on prose where
the duel buys an execution plan.

What this is worth is measurable in the case that prompted it: a nine-MR feature inside a payments
module, where every slice inherited the sensitive bump from the module's name. The slices that
changed control flow returned real blockers. The one that only moved log levels between Monolog
channels ran a full panel at raised effort and returned three sentences, all of them saying nothing
was found. Same list, same rule, opposite value — because the rule was reading the path and not the
change.

A demotion is the one place a missed defect is expensive, so it is never silent: the review artifact
records which of the two the diff was, and why.
## v0.58.0 — The one harness that can reschedule itself had no adapter  ·  2026-09-12

**In short**
- **A fourth adapter: Hermes Agent.** `adapters/install.sh hermes` puts the 29 commands in `~/.hermes/skills/`, invoked `/flow-feat-start`, `/flow-bug-fix`, `/flow-work-status`.
- **Nothing in the generator had to be invented**: Hermes reads the agentskills.io `SKILL.md` layout Codex already gets, and invokes it with a slash like opencode.
- **`work:watch` loses its cron caveat** — Hermes schedules itself (`/cron add "every 30m" "…"`), the first adapter whose autopilot needs nothing outside the agent.
- **Subagents with nothing to declare**: `delegate_task` builds each child from the prompt it is handed, so the `agents` map in `FLOW.md` names a role to state, not a definition to install.
- **`FLOW.hermes.md`** is the new overlay, and `config.snippet.yaml` holds the MCP, delegation and cron keys to merge into `~/.hermes/config.yaml`.

Three adapters existed because three terminal agents had users running real work through them.
Hermes Agent is the fourth, and the cheapest to add: its skills are folders with a `SKILL.md` keyed
by `name:` — the same shape the Codex adapter has emitted since v0.30.0 — read from
`~/.hermes/skills/` and invoked with a slash. So the generator gained one target, not one format:
Codex's wrapper on opencode's prefix, and the prose the mirrors carry is the plugin's, verbatim,
like every other mirror.

What it buys is one honest paragraph back. Every adapter until now had to say that
`/flow:work:watch` cannot re-wake itself, that a cycle ends when it ends, and that repeating it is
the user's cron job. Hermes has its own scheduler, so the loop closes inside the agent:
`/cron add "every 30m" "/flow-work-watch PROJ-412"`. What does not port is continuity — each firing
is a fresh session with no history — which is precisely what `monitor.md` was written for, and why
the watch has always re-read it instead of remembering. A firing can also retire its own job, but
only with `cron.allow_agent_scheduling: true`; off by default, you stop the watch yourself.

Two things read differently here and are worth knowing before the first run. Subagents are not
declared anywhere: `delegate_task` builds each child from the `goal` and `context` it is given, so a
name in `agents.<role>` is a role to state in that prompt. And a round's model is
`delegation.model`, one value for every child, with no per-task override — so `models.agents` and
`models.workers` are honoured by setting that key, and a round cannot mix two models.

Unchanged for everyone else: the plugin, the three existing adapters, and every `FLOW.md` in a repo.
And the same warning the other three carry applies to this one — the mirrors are checked for shape,
prefix, cited paths and install location, and nobody has yet run a full chain inside Hermes.

## v0.57.0 — Every extra MR/PR now has to name what it buys  ·  2026-09-10

**In short**
- **`/flow:feat:plan` stops treating "it could merge on its own" as a reason to split.** That was a test of viability, and with enough scaffolding almost every slice passes it.
- **Each MR/PR must claim one of four criteria**: it repairs something broken today, it closes a ticket that stands alone, it unblocks two or more later slices, or its halves are asymmetric. None of the four → it is part of another MR/PR.
- **A merge test runs before the plan is returned**: every pair inside a wave, and every link whose dependent is its only one. "They close different tickets" and "the first is scaffolding" are not reasons to keep them apart.
- **The target becomes the number of waves, not the size of each MR/PR** — a second MR/PR inside an existing wave is cheap, another wave costs a full merge, pipeline and rebase round for everything downstream.
- **Over three waves the plan is challenged**, and the artifact keeps a `Merge test` section recording the pairs considered.

The only hard criterion this phase had was that each MR/PR must be able to live on the main branch
alone even if the following ones never land. That sentence decides whether a split is *possible*.
It says nothing about whether it is *worth it* — and a feature flag, a nullable column or a few
lines of temporarily dead code will carry almost any slice over that bar. A filter that rarely
refuses is not a filter, and plans came back split further than anyone had asked for, with each
extra MR/PR pulling a whole build, review, validate and ship cycle behind it.

What was missing is the other half of the question: what does this split buy that merging would
lose? So the brief now asks for it in three places. Each proposed MR/PR names which of the four
criteria it is claiming and how. Every adjacent pair goes through an explicit merge test, and the
two answers that look like reasons but are not — one MR/PR can close several tickets, and
scaffolding has no product value of its own — are named as the ones that do not survive it. And the
thing being minimised changes: not the size of a slice but the length of the chain, because that is
what the person waiting actually pays.

The count that used to be checked was the number of MRs/PRs, which invited the answer "yes, but
these are all small ones". Now it is the waves: over three, the links that produce them go back
through the merge test, and whatever survives has to name the dependency that makes the chain
unavoidable. A single-MR/PR plan is unaffected, and forcing an artificial split remains explicitly
forbidden.

## v0.56.1 — Fourteen commands named a model key that had been retired  ·  2026-09-09

**In short**
- **Every command's `Models:` line now names only the two keys that exist** — `models.agents` and `models.workers` — instead of the phase-shaped `study`/`code`/`test`/`review` that v0.50.0 removed.
- **A command that launches no subagent says so**: `feat:start`, `bug:start` and `bug:postmortem` no longer imply there is anything to configure for them.
- **The preflight pins that line to its three legal forms**, closing the blind spot that let the stale one survive six releases.

v0.50.0 collapsed the five phase-named `models.*` keys into two, because an agent cannot switch its
own model and the value only ever reached the subagents. The keys went; the fourteen headers that
advertised them did not. A reader following `Models key for this command: \`review\`` was being sent
to configuration that no longer resolves, and `/flow:doctor` would not print it because the key is
not in the template any more.

Each line was rewritten against what its command actually launches: nothing (the model you launched
it with), improvised subagents (`models.agents`), or those plus parallel rounds (`models.workers`).
`check_template_keys_are_read` could not have caught this — it walks template → commands, and the
stale clause named its key bare, not section-qualified. So `check_models_clause` pins the clause
itself to its three legal forms.

## v0.56.0 — A Claude model no longer leaks into Codex  ·  2026-09-09

**In short**
- **`FLOW.md` remains the shared base**, so every existing repository behaves exactly as before.
- **Each harness may add one sparse overlay**: `FLOW.claude.md`, `FLOW.codex.md`, `FLOW.opencode.md`, or `FLOW.gemini.md`; the active file wins key by key, and an explicitly empty key masks the base.
- **`/flow:init` separates new harness-owned values without migrating old files**, creates no empty overlay, and offers root-only gitignore patterns for both shapes.
- **`/flow:doctor` shows each effective value's source**, while `/flow:next` recognises a base, an active overlay, or both as configured.

One personal configuration file was being read by four products with different model catalogues,
agent registries, skills, and orchestration tools. A value valid in Claude could therefore be handed
unchanged to Codex. Commands now resolve the common base and only the overlay belonging to the
product executing them. Lists replace as a unit; overlay conventions are additive; inactive and
unknown overlays never affect a run.

## v0.55.0 — Installing it on Codex no longer means cloning the repo  ·  2026-09-09

**In short**
- **`codex plugin add flow@flow-plugins` now installs the whole workflow set.** Add the marketplace once (`codex plugin marketplace add https://github.com/mashware/flow-workflows.git`), and `codex plugin marketplace upgrade` updates it — no clone, no installer.
- **Codex namespaces a plugin's skills**, so those are `$flow:feat-start`, `$flow:bug-fix`, `$flow:work-status`, and the shared rules are the sibling skill `$flow:flow-core`.
- **The package is generated, like every other mirror**: `plugins/flow/codex-skills/` and `plugins/flow/.codex-plugin/plugin.json`, written by `script/adapter-build.py` from the same commands. Claude Code reads neither.
- **The loose-skill adapter stays** for a single repo's `.agents/skills/` or an unpublished build: `adapters/install.sh codex`, invoked `$flow-feat-start`.
- **One wart, no fix**: Codex's importer still adds `$flow:source-command-next`, a duplicate of `$flow:next`. Nothing in the manifest turns it off.

**A plugin Codex installs but cannot run is worse than no plugin.** v0.54.0 established that Codex
drops 28 of the 29 commands when it converts them, and answered it with an adapter you install by
hand from a clone. That is the right answer for one person with the repo already checked out and the
wrong one for everybody else: the whole point of a marketplace is that a user types two commands and
has the thing. So the package now carries what Codex actually reads. `.codex-plugin/plugin.json`
takes precedence over `.claude-plugin/plugin.json` for Codex and nothing else looks at it; its
`skills` field points at `codex-skills/`, a generated folder of the same 29 workflows plus the shared
rules. Codex loads them whole — the ~4 KB ceiling belongs to its command converter, not to skills; a
10 KB probe skill loads fine, and so does the 36 KB `feat-ship`.

**Being inside a package changes three things, and the generator knows all three.** The names lose
their `flow-` prefix, because Codex prefixes them itself: `$flow:feat-start`, not
`$flow:flow-feat-start`. The pointer at the shared rules goes back to being what the plugin says
verbatim — *"Load the `flow:flow-core` skill first"* — because in a Codex package that skill exists
under exactly that name, where the loose adapter has to send you to a file under `~/.claude/flow/`.
And `${CLAUDE_PLUGIN_ROOT}`, which `news` and `doctor` cite for the changelog and the manifest,
becomes `../..`, the plugin root two folders above any skill file, with a legend line saying so.

**Also**: `news` described the plugin root as *"unset"*, a sentence that is true only in Claude Code,
where it is an environment variable. Every mirror now names the file it would be missing instead.
The smoke test learned the packaged shape — a fourth mirror, its own invocation prefix, and a
lookbehind that stops reading `../flow-core/SKILL.md` as an invocation.

## v0.54.0 — Codex installed the plugin and kept one command out of twenty-nine  ·  2026-09-09

**In short**
- **The Codex adapter is a set of skills now**, not custom prompts: `install.sh codex` writes `~/.codex/skills/flow-*/SKILL.md`, and `install.sh codex project` writes the repo's own `.agents/skills/`. They are invoked with `$flow-feat-start`, `$flow-bug-fix`, `$flow-work-status`.
- **Installing this repo as a Codex plugin gives you one workflow, not twenty-nine.** Codex converts Claude Code `commands/` into skills on install and silently drops any whose rendered skill passes ~4 KB or whose body uses `$ARGUMENTS` — every `flow` command but `next`.
- **`~/.codex/prompts/` is no longer a target.** Recent Codex versions discover skills; the directory the installer used to write into does not exist on a current install.
- **Every generated adapter file said `\g<what>`** where it should have said what the shared rules contain — 87 files across all three harnesses, one line each, since the generator landed.
- **The smoke test reads the new shape**: a Codex mirror must carry a `name:` matching its folder, and every invocation in it must use `$`.

**A plugin Codex can install is not a plugin Codex can run.** Codex reads this repo's marketplace,
the manifest, `skills/` and the hooks, so installing it looks like it worked. What it does not read
is `commands/`: on install it renders each one into a skill of its own under
`.codex-plugin/migrated-command-skills/`, and its converter has two limits nothing reports — a
rendered skill over roughly 4 000 characters is dropped, and so is any command whose body contains
`$ARGUMENTS`. The `flow` commands run from 3 KB to 36 KB and ten of them take an argument, so
exactly one survived: `next`, as `$source-command-next`. Measured on Codex CLI 0.153.4 by installing
probe plugins with graded sizes; the cut sits between 3 800 and 4 000 bytes of source.

**So the adapter stops pretending to be a prompt.** `adapters/codex/prompts/*.md` is now
`adapters/codex/skills/flow-*/SKILL.md`: the same generated body, wrapped in the frontmatter Codex
keys a skill by, with every `/flow-…` invocation in the prose rewritten to `$flow-…`. Because skills
substitute nothing into the body, the legend after each title now also defines `$ARGUMENTS` as
whatever the user typed after the skill name. And because Codex discovers `.agents/skills/` inside a
repo, `install.sh codex project` finally means something — it used to warn that Codex had no
per-project directory and install globally instead.

**`\g<what>`, 87 times.** The generator rewrites the plugin's *"Load the `flow:flow-core` skill
first (shared rules: …)"* into *"Read `~/.claude/flow/CORE.<tool>.md` first (…)"*, and it built the
replacement with a lambda — where a backreference is just text. Every opencode, Gemini and Codex
mirror has been telling its agent to read the core rules `(\g<what>)` since the adapters became
build output. The parenthetical is back.

## v0.53.0 — Four commands that were steps of another one  ·  2026-09-09

**In short**
- **32 commands → 28.** `config` folds into `doctor`, `feat:brainstorm` into `feat:design` §1.5, `bug:diagnose` into `bug:investigate` §1.5, and `save-knowledge` into flow-core §0 as the step it always was.
- **`/flow:doctor` now answers the whole question**: what this repo's `FLOW.md` resolves to (§1.5), then whether the world it assumes exists (§2). One question had two commands answering different halves.
- **The bug chain on S is `start → investigate (reproduce only) → fix → …`**, which is what it already was under two names. The feature chain on M/L is `start → design → plan → …`, with the approach panel as `design` §1.5.
- **Nothing is lost from an existing work.** `phase: "brainstorm"` maps to `design`, `phase: "diagnose"` to `investigate`; `resume` says which mapping it applied, and the old `02-*.md` artifacts are read as that section's output.
- **The preflight refuses an orphan command** — one nothing links to from another command, `flow-core`, or the README. `save-knowledge` would have shown up.

**Two commands answering one question.** `/flow:config` printed what `FLOW.md` says; `/flow:doctor`
checked whether the environment honours it. Nobody wants one of those answers on its own: a key
nobody set is the commonest reason a `doctor` finding looks broken, and a tool that is missing is the
commonest reason a `config` value does nothing. So `doctor` prints the effective configuration first
— the resolved knowledge roles, the two model keys, the defaults that keep being used, the problems
in the file itself — and then runs the six areas of environment checks. `config` is gone; the
description of `doctor` says what it now covers.

**`brainstorm` wrote a file only `design` ever read.** 124 lines whose whole output was
`02-brainstorm.md`, consumed by exactly one command, on M/L only. It is now `design` §1.5
"Approaches": the same panel, the same lenses, the same cross-critique on L, the same ceilings, the
same *"choosing is a genuine decision point"* — and its output is the first section of
`03-design.md` instead of a file of its own. XS and S skip §1.5 exactly as they skipped the command.

**`diagnose` and `investigate` were reproduce-then-explain.** Five shared headings, and the S-size
table already ran `diagnose → fix` with no `investigate` between them, which is to say: on S the
"investigation" was the reproduction. Now `investigate` §1.5 reproduces — the symptom knowledge
query, the minimal case by surface, locating the code, the size re-check, and *"cannot reproduce it"*
as a legitimate stop — and §3 finds the cause. `03-investigation.md` carries both halves.

**`save-knowledge` was already a step.** `ship` and `postmortem` invoked it as a skill; nothing
linked to it as a command. Its 24 lines are now flow-core §0 — *how a consolidation runs* — called by
`ship`, `postmortem` and, new, `abandon`, which is where it matters most: nobody comes back to read
`99-abandoned.md`, and what the analysis learned about the domain is true whether or not the feature
shipped. A mid-work save is an extra option in `/flow:work:status` when the branch has staging.

**Not merged, on purpose.** `feat:review` vs `bug:review`, `feat:ship` vs `bug:ship`, `feat:validate`
vs `bug:validate`, `feat:start` vs `bug:start`: line similarity 0.23-0.34, at most 7 of ~20 headings
shared. They diverged deliberately and merging them would save nothing. `next` / `resume` / `status`
stay three entry points with clear roles. And the five commands outside both chains — `watch`,
`clean`, `daily`, `try`, `news` — stay in the core plugin.

## v0.52.0 — The wizard asked on day one about things that matter in week three  ·  2026-09-09

**In short**
- **`/flow:init` asks five questions**: tracker, base branch (only when detection fails), autonomy mode, the quality commands as one block, and git-ignore. Everything §2 detects is one confirmation screen, not a questionnaire.
- **Every other key is offered by the phase that first needs it**, at a stop it was making anyway — `agents.<role>` when a panel improvises a role, `quality.review_depth` when a review goes over budget, `data.volumes` when the duel comes back schema-only, `quality.functional_check` when `validate` finds a runnable app and no way to drive it, `tracker.*_cmd` the first time a ticket could be transitioned.
- **`manual` only, one key per work, never its own question** — it is an extra option on a stop that was already happening.
- **`guided`/`auto` never ask**: the default is taken and recorded in the new `meta.json.defaults_used[]`. Asking there is the never-a-question contract breaking one reasonable question at a time.
- **`/flow:config` adds them up** across every work, `_archive/` included, and prints the line to paste for the keys that keep defaulting.

**Half of the wizard's questions had no answer yet.** Which agent reviews security — none exist on a
fresh machine. How deep reviews should go — you have not seen a cost line. How big the hot tables are
— that is a lookup, and being asked to do one in the middle of a wizard is homework, not
configuration. The honest answer to each was *skip*, and skipping was final: `FLOW.md` got written
once, in the dark, and the keys that would actually have helped never got a second chance to be
asked.

**The fix is not fewer keys, it is a better moment.** A review that had to improvise
`agents.security` on a diff touching authentication knows exactly which key is missing and why it
matters, and it is already stopping to report its findings. So it adds one option to that stop —
*"write `agents.security: <name>` to FLOW.md"* — and nothing else changes: no new question, no
interruption, at most one key per work, and only for keys on a short list in flow-core §0. A key
whose default is fine forever (`request_sections`, `worktree_path`, `knowledge.timeout_s`) never
appears there, in any mode.

**In `guided` and `auto` the answer is to record, not to ask.** Those modes exist so a run can go
from brief to `ship` unattended; a phase that stops to offer a configuration line, however
reasonable, is the exact failure the never-ask list was written to prevent. Instead the resolution
lands in `meta.json.defaults_used[]` — key, default, phase — and `/flow:config` aggregates it across
every work on disk. A default used in four works out of four is a decision that has been taken four
times, and that is the sentence the block is there to let you read.

## v0.51.0 — You said it once, the agent complied, and the next work proposed the same thing again  ·  2026-09-09

**In short**
- **A correction you make mid-phase is now recorded as a candidate convention**: `meta.json.conventions_candidates[]` plus a `## Conventions learned` row in the phase artifact. Nothing is asked while you are working.
- **The test is one question**: would the same correction apply to an unrelated ticket in this repo? Yes → a convention. No → it stays in the artifact of the phase that heard it.
- **`review`'s idiom audit reads them in the same work**, so a rule learned in `build` is enforced on that MR/PR rather than the next one.
- **`ship` offers them once, at Close** — Add to FLOW.md · Not a rule · Later, or **Replace** when it contradicts a line already there. In every mode, because it edits a file in your tree.
- **Never domain knowledge.** The *why* of the business still goes to the knowledge store; the *what* of the code goes to `FLOW.md`. Two buckets, two destinations.

**Four sentences a repo hears over and over.** *«We don't put that in a listener here, use a message
handler.»* *«Never mock the repository in that layer.»* *«The test command is `make test-unit`, not
`bin/phpunit`.»* *«Stop proposing a DTO for that, we pass the entity.»* Each is said once, in `build`
or in `review`, the agent complies, and the next work on the same repo proposes the same thing again.
The destination existed the whole time — `FLOW.md`'s `conventions` and `quality` — and nothing on the
path from the correction to that file was automatic: you had to notice you had said it three times
and go and edit it by hand.

**The knowledge store was deliberately not that place.** `knowledge.stage`/`save` is about the *why*
of the business, never the *what* of the code, and that filter is right and unchanged. What it left
without a home is this other bucket, and this release gives it one: capture at the moment of the
correction, no interpretation and no question, and one offer at the end of the work.

**Flow can do this precisely because it knows when a correction happens** — at a stop, in a named
phase, about a specific diff. The candidate keeps the user's own sentence rather than a policy
rewrite of it, records which stop it came from, and marks whether it belongs in `conventions` or in a
`quality` key. Duplicates never reach the question: a rule already in the file, in any wording, is
dropped silently, and one that contradicts a line that is there is offered as **Replace**, both lines
shown, the current one first.

**Asked in every mode, `auto` included, and asked exactly once.** `FLOW.md` is personal config, so
this is not a team decision — but it is an edit to a file in the tree, which is the same bar
`KNOWLEDGE.md`'s first creation has to clear. Declining a candidate is permanent: it is never offered
again, in this work or a later one.

## v0.50.0 — Seventy-five keys, two of which nothing read and five that promised what the harness cannot do  ·  2026-09-09

**In short**
- **Eight keys retired, 75 → 67.** `domain_memory.enabled`, `quality.frontend_test`, `agents.frontend_test`, `git.train_chain`, `git.request_term`, and the five `models.*` step-kind keys collapsed into two.
- **`models` is now `agents` and `workers`.** The old five were named after phases the main agent runs itself — and an agent cannot switch its own model, so the value only ever reached the subagents. The two that remain name exactly what can be set.
- **`git.host` admits the forges `/flow:init` already detects** — `gitlab | github | bitbucket | azure | gitea` — each with its term and default CLI in one table. The term is never configured; it follows the host.
- **The train follows `autonomy.mode`.** `manual` asks before the next MR/PR, `guided`/`auto` continue. The `wait` behaviour goes: a run that wants it answers *no*.
- **The preflight refuses a key nothing reads.** `check.py` now cross-references every template key against the commands and `flow-core` — it would have caught `models.study` on the day it was written.

**Breaking.** A `FLOW.md` carrying any of the retired keys keeps working — nothing errors, the keys
are simply not read — and `/flow:config` names them in one line each. What to do:

| Retired | Instead |
|---|---|
| `domain_memory.enabled: true` | Name the four tools under `knowledge` (`search`, `stage`, `read_staging`, `save`) |
| `quality.frontend_test` | Chain it into `quality.test`: `make test && make test-frontend` |
| `agents.frontend_test` | `agents.testing` covers the tests, `agents.frontend` the interface code |
| `git.train_chain` | Nothing — the train follows `autonomy.mode`; `wait` is answering *no* in `manual` |
| `git.request_term` | Nothing — the term follows `git.host` |
| `models.study` / `code` / `test` / `review` | `models.agents` for every improvised subagent; `models.workers` still names the fan-out rounds |

**Every key costs the same, whether or not anything reads it**: a paragraph in the template, a row in
CONFIGURATION, a branch in `init`, a row in `config`, a check in `doctor`, and a reader deciding
whether it applies to them. Cross-referencing all 75 against the commands that actually resolve them
found two that nothing read — `models.study` and `models.test`, documented and printed by
`/flow:config` for eight releases while flow-core's *"each command names its `models` key"* was never
carried out by the eight `study` commands or the two `test` ones — and five more that said the same
thing twice or derived from a key next to them.

**The `models` collapse is the one that is a decision rather than a cleanup.** The five keys were
named by kind of step, and the main agent cannot switch its own model: reading a ticket, writing a
design and writing the code all happen on the thread you launched, whatever the key says. So `study`
and `code` resolved to *"reported at the handoff, not applied"* for their headline case, which is a
key that misleads. What can be set is the subagents, and there are two kinds: the ones a command
improvises (`agents`) and the fan-out rounds where cost multiplies (`workers`, falling back to
`agents`). A phase that would read better on another model still says so in one line at the handoff —
it just no longer pretends a key controls it.

**One inconsistency found on the way.** `/flow:init` detects Bitbucket, Azure DevOps and Gitea and
writes them into `git.host`, while the template's enum admitted `gitlab | github` — so three of the
five hosts the wizard writes were undocumented values. The enum now names all five, with the term
and the default CLI per host in one table, which is also what let `request_term` go: a GitLab repo
that calls them PRs is not a thing that exists.

**And a guard, so this does not come back.** `check.py` reads every key out of the template and
requires that some command or `flow-core` names it. The free-text sections (`conventions`, `notes`)
are exempt; everything else has to be read by something.

## v0.49.0 — Day one reached `agents:` with nothing to name  ·  2026-09-09

**In short**
- **`examples/symfony/` ships a complete, worked stack**: a filled-in `FLOW.md` and the four reviewers a Symfony + Doctrine + MySQL repo actually wants, with a README on what to change for Laravel or plain PHP.
- **Nothing loads it.** It is an example, not a default — the plugin still ships no agents and no review skill, for the same reason as before.
- **`/flow:init` names it in one line**, only when the detected stack is PHP, and never copies anything on its own.
- **The preflight validates the example against the template**, so a key retired in `FLOW.template.md` cannot leave the example advertising a key nothing reads.

**The most elaborate part of the plugin runs on `code-review` alone on a fresh install.** Flow ships
no agents on purpose: they are language- and project-specific, and a plugin that shipped one stack's
reviewers as everyone's default would be wrong three times out of four. PHILOSOPHY states the
decision and states its price — *"you name what you have"* — and says nothing about what that price
does on the first day, which is that `/flow:init` reaches `agents:` and the honest answer is
*"empty, fill it in later"*. The review panel, the reinforcements, the query duel's challenger: all
of them degrade to `general-purpose` because there is nothing on the machine to name.

**One worked stack, visibly one stack.** `plugins/flow/examples/symfony/` holds a `FLOW.md` filled
in end to end — `quality.*` against a Makefile, `data.explain_cmd` and `data.schema_cmd` through
Docker Compose, `data.volumes` with real row counts, ten conventions that read like a repo's rather
than a style guide's — and four agents written the way `review` briefs a reviewer, each with the
report contract of flow-core §6 at the end: under 250 words, findings only, one line each as
`file:line` + what is wrong + the fix. A framework reviewer for layering and Messenger, a Doctrine
reviewer that judges a query on its plan rather than on its mapping, a security reviewer that tags
severity because a high finding is a hard gate, and a test guide built around the one question that
catches a test proving nothing.

**The boundary is written where it will be read.** The folder's README opens by saying it is an
example, that nothing loads it, and how to copy it — per repo or per machine — followed by
`/flow:doctor` to confirm the names resolve. `/flow:init` mentions it in one line when it detects
PHP and stays silent otherwise. And `check.py` now parses every `examples/*/FLOW.md` against the
template's key set: the example cannot drift from the real keys, the same way the reference table
cannot.

## v0.48.0 — Every session began by asking the flow where you were  ·  2026-09-09

**In short**
- **A new SessionStart hook prints where you left off**: `PROJ-123 · M · phase build · MR #2 of 3`, and one line with what the last session was actually doing — read off `meta.json`, `panel.json` and `00-summary.md`, before you type anything.
- **A follow-up somebody accepted and nobody started gets one line too**, from open works and from `_archive/`, where it is otherwise invisible.
- **Silent unless it has something to say.** No `.claude/work/`, no work on this branch, no git — nothing printed. It runs in every repo the plugin is installed in, so noise there was the failure mode to design against.
- **Degrades, never lies.** No `jq` anywhere; an unreadable `meta.json` still prints *"a work exists on this branch"*, and a `panel.json` whose phase disagrees with `meta.json` says which phase was still running when the session ended.
- **The preflight now refuses a hook with no test.** Thirteen cases for this one, including a worktree checkout and the hook being run from the wrong directory.

**The state was all on disk and nothing read it.** `meta.json` holds the phase, `00-summary.md` the
fifteen-line handoff, `panel.json` what was running when the last session ended — and none of it was
touched until the user typed `/flow:next` or `/flow:work:resume`. The one hook that fired at session
start talked about the plugin's own version. So the first thing a user did in every session was ask
the flow where they were, and the answer was one `cat` away the whole time. It now arrives before
the first prompt:

```
PROJ-123 · M · phase build · MR #2 of 3
Last stop: unit suite and the test agent over #2 — /flow:work:resume
```

**The hook runs in every repo the plugin is installed in, which decides most of its design.** It
resolves the work exactly as `/flow:next` §1 does — the branch, then a `meta.json` whose `branch`,
`mrs[].branch` or `worktree` matches — and exits without a word when there is no match, no work
folder, or no git. In a worktree it looks in the main checkout too, because `.claude/work/` is
git-ignored in most repos and never travelled; and it reads the repo from the event's `cwd`, not
from wherever the harness happened to run it, which is the bug the push guard shipped in v0.35.1.
There is no `jq` dependency: `grep`, `sed` and `awk` over two JSON files, and every failure path
falls back to a shorter true line rather than to silence.

**`panel.json` earns its keep here.** It carries the phase that was *running*, while `meta.json`
advances only when a phase closes — so when the two disagree, the last session stopped inside a
phase that never finished, and the hook says which one. That is the case the panel was built to
expose, and until now nothing looked at it between sessions.

**A hook without a test is now a preflight failure.** Three hooks ship, three case files exercise
them, and `check.py` refuses a fourth that no test names. This one is covered against a throwaway
repo per case: no work · no match · a match with and without a panel · panel and meta disagreeing ·
an MR/PR train · an archived work alone · an accepted follow-up nobody started · a worktree · an
unreadable `meta.json` · the hook invoked from `/`.

## v0.47.1 — The first screen explained the machinery before anyone had seen a work run  ·  2026-09-09

**In short**
- **A "first minute" block right after the Quickstart**: one XS work, four commands, the stop each one prints, and the six files it leaves on disk. Nothing else in the README is read before it.
- **The command tables move below the autonomy dial** — a reader deciding whether to try it does not read 31 rows; one who has decided does.
- **Three claims before the tables**, one line each: the dial that does not decay · the agent budget with its cost line · deferred work that is triaged once and never evaporates.
- **PHILOSOPHY says why flow never asks you to compact** — the phase boundary already is the compaction point, and `/compact` bills the cached prefix to paraphrase exactly what `review` reads verbatim.
- **`CONTRIBUTING.md`, two issue forms and a PR template**: what we want, what we will not take, and the four preflight commands as a checklist.

**Documentation only — no command, hook or schema changed.**

**The README was complete, honest, and dense from the first line.** Before a reader had seen a
single work run they met two chains with size pruning, thirty-one commands in two tables, three
autonomy modes, five hard gates, a twelve-file work folder, `panel.json` with its `mark` vocabulary
and the deferred-work mechanism. Every one of those earns its place; none of them answers the
question a first-time reader actually has, which is *what happens when I type the first command and
what do I have at the end*. So that answer now comes first, as a transcript rather than a
description: four commands, the header each one stops with, and the tree of the work it created —
the real one, six files, not the full schema. The dense sections keep every word and move one screen
down.

**The compaction decision existed only in a conversation.** We decided against ever suggesting
`/compact` between phases, for two reasons — it replaces the cached prefix, so the next turn pays
the whole context again at write price, and it paraphrases precisely the material the next phase
reads most carefully, the design's contract shapes and the build log's deviations. `grep -ri compact
docs/` found nothing. It is now a section in PHILOSOPHY, with the honest exception named (a single
long `build`), the alternative spelled out (a new session and `/flow:work:resume`, which rebuilds
from the record rather than from a summary of it), and an entry in CONCEPTS for the phase boundary.

**A contributor had to reverse-engineer the conventions from the existing issues.** That an issue is
*Problem / Proposal / Files*, that the adapters are generated and never edited by hand, that a hook
change ships with its test, that version and CHANGELOG move together or the preflight refuses the
tree. `CONTRIBUTING.md` states all of it in one screen, together with what will not be taken and why
— agents or a review skill inside the plugin, a default model, a stack-specific hook, a `FLOW.md`
key for something that can be derived. The two issue forms and the PR template carry the same shape.

## v0.47.0 — One ticket, seven parked findings, and nobody had tried to refute a single one  ·  2026-09-08

**In short**
- **A skeptic now sorts deferred work before you see it.** 3 or more parked findings at `ship`'s Close go to an agent whose job is to *refute* that each deserves a ticket — burden of proof on the finding, exactly as `review` §6 already treats an ambiguous code finding.
- **New `tracker.followup_ask_max` (empty → 2)**: a finished work can turn into at most two questions, whatever the phases found. Everything above the ceiling, and everything the skeptic ruled real-but-nobody's-next-task, goes to the debt log without a question.
- **`tooling` stops asking altogether** — choosing the kind already decided its destination; asking *Log it* about a lint floor with slack in it was one question too many.
- **The bar is written down** (flow-core §7): who notices and when · how likely the path actually is · whether waiting costs more than doing it now. Three yeses or it stays in the phase artifact, where it is already written in context.
- **One line on screen, never one per entry**: the one that escalated, in product terms, plus a count and a destination for the rest.

**Seven findings out of one ticket is not seven problems.** It is one problem and six reading notes
wearing its clothes — «the state is not trimmed», «the multi-product subscription», «the coupling
through the identity map» — each true, none of them anybody's next task, all seven handed to the user
at Close as *«seven parked findings await a decision»*. Say yes to that list and it is seven new
tickets; say no seven times and the survey is a tax on finishing. A developer who spends a day inside
unfamiliar code sees twenty such things and reports one or two, and is right to: they weigh who
notices, how likely it is, and what waiting costs. The flow weighed nothing. §7 told a phase **how**
to record a deferral and never **what deserves recording**, and the eight capture points — design,
plan, build, validate, review, fix, postmortem — each contributed one, in good faith.

**The filter already existed, on the other half of the plugin.** `/flow:*:review` refuses to hand
over an unverified finding: its §6 gives each ambiguous one to a skeptic told to refute it, with the
burden of proof on the finding and *«when the evidence is genuinely ambiguous, refute»*. Deferred work
reached the user through no filter at all, judged only by the phase that parked it — the one party
that cannot judge it, having just found it. So the same gate now stands on this side, with the same
ceilings (`agents.fanout_max`, `budget_max`, and it is the first phase dropped when the budget is
spent) and three verdicts: `ticket` (a named subject, a path someone has seen, waiting costing more),
`log` (real, and nobody's next task), `drop` (no subject at all). Ambiguous is not `ticket`. Under
three candidates no agent runs — the command applies the bar itself.

**Nothing is lost; things stop being escalated.** A `drop` stays readable in the artifact and in
`meta.json` with the skeptic's reason, and never appears again in `status`, `daily` or `next`. A `log`
becomes a line in `tracker.debt_log`, on the branch, travelling with the MR/PR, read by whoever next
works on the machinery and triaged by nobody. What survives — at most `followup_ask_max` of them — is
the only thing that becomes a question, and it is asked once. `followup_ask_max: 0` for repos that
would rather read a log than answer a survey.

## v0.46.0 — Three product questions became three tickets, and each ticket a day's work  ·  2026-09-08

**In short**
- A **product decision the current diff depends on is asked the moment it surfaces**, in every mode, `auto` included; a new `decision` kind records only the ones the user chose to defer, and `ship` re-asks them as questions, never as *do it / not worth it*.
- `bug:fix` gains **§4.2 Is it still a bug?**: a fix that grows a mechanism is reclassified as a feature **in place**, before a line exists; the brief gate has exactly two options, never a widening third.
- Every `review` and `validate` Close **stages what it taught** — the phase that finds the most was the only one that never did.
- New `tooling` kind and `tracker.debt_log` (empty → `docs/DEBT.md`): gaps in the repo's own machinery are **logged** in a versioned file, not opened as issues.

**One afternoon, one repo: two bugs closed, twelve issues opened, backlog from 28 to 32.** Three of
the twelve were questions — *what does the window say when a console goes quiet?*, *does closing a
pane kill what it left running?*, *may a notice fill the whole console?* — each two minutes of the
user's, each filed as a ticket because the flow said deferred work is triaged once, at `ship`. That
rule is right for **work**: mid-build is the worst moment to decide whether a neighbouring defect
deserves a ticket. It is wrong for a **decision the diff depends on**, because parking it does not
shrink the diff — it makes the diff guess, and the guess ships, gets reviewed, and comes back as a
work with its own start, diagnosis, fix and review to answer what was one question. The test is a
line: *if the answer changes what the code being written does now, ask now; if it changes what someone
builds later, record it.* The never-ask list of `auto` is about flow mechanics; a product decision is
the opposite of mechanics. A `followups[]` entry whose title is a question is now named as the
mistake it is.

**The same afternoon's other lesson: a size-S "fix" that took three review rounds, seventeen
blockers and two redesigns.** The first seven blockers lived entirely in the half a third option on
the brief gate had let in — *include the click too* — and every one of them was a design finding, not a
code finding. The bug chain has no design phase: a mechanism written inside «apply the fix» is designed
while it is typed, reviewed after it exists, and redesigned in review, which is the most expensive place
to design anything. `bug:fix` §4.2 checks twice — at the brief, and the moment the diff grows a type two
modules must agree on — and stops to reclassify **in place**: same ticket, same branch, `type = "feat"`,
the diagnosis kept as the feature's «why», then `design` (or `brainstorm`) before a line is written. And
the gate is two options again: a user who wants more says *no*, and the wider brief is asked whole.

**Seventeen blockers and zero knowledge cards.** `investigate` and `design` staged findings; `review`
— where this plugin learns most about a project — never did, so a lesson like *a mutation series only
tests what its author imagined to mutate* lived in a work folder that gets archived unread. Both
reviews and both validates now stage at their Close, under the same evidence rule as `design`: one
line of evidence per finding or it is not staged, and never a `save` there.

**Eighteen of thirty-two open issues were about the repo's own machinery**, not the product: a floor
without a subject, a ratchet never checked against the tree, a stale card. Real, and nobody's next
task. They competed for attention with defects a user would notice and made the backlog's number lie.
The new `tooling` kind goes to a **debt log** — `tracker.debt_log`, a versioned Markdown file the
survey offers as *Log it* first — read by whoever next touches the machinery and triaged by nobody.
`status` and `daily` stop showing what was logged.

Mirrored across the opencode, Gemini CLI and Codex adapters by the generator.

## v0.45.1 — Fifteen agents inherited a model nobody had chosen for them  ·  2026-09-07

**In short**
- A fan-out of **4 or more** subagents now says, in one line, that it inherits this thread's model when the fan-out key is empty.
- The review artifact carries an `Agent models` line: the configured values, or "inherited", plus which agents kept their own.
- It names the **key**, never a model — no default, no suggestion, no ranking. The empty default stays the default.

Most of what a review launches has no agent definition of its own: the skeptics, the coverage
auditor, the contract verifier. With `models.workers` and `models.review` empty — which is the
documented default, and how `/flow:init` leaves them — those agents inherit the model of the thread
that launched them. That is the right behaviour for one subagent and an unpriced blank cheque for a
round of fifteen, all the more so because the members that *do* carry a definition (the panel's
specialists) quietly run on whatever their own frontmatter says, so a single round can mix two or
three models and report none of them.

Nothing about the default changes. **Which model is cheap, capable or appropriate is not this
plugin's call** — it changes every few months, differs per harness and per account, and belongs to
whoever pays for the tokens; v0.34.0 removed the two lines that had been handing out vendor tiers and
they are not coming back. What was missing is not a value but a sentence: before the first round of
four or more, one line saying how many agents are about to run and that they inherit this thread's
model because no key is set — **naming the key, never a model** — and the same fact on the artifact's
new `Agent models` line, next to the cost. A harness that cannot report the model it runs on says the
round inherits it, and that is the whole line. Never a question, never a gate.

## v0.45.0 — Every round obeyed its cap, and the review still launched twenty-nine agents  ·  2026-09-07

**In short**
- New `agents.budget_max` (empty → **12**) caps what **one command run** launches in total, across every round.
- Each fan-out command declares **which phase it gives up first**; four phases of `review` are never dropped for cost.
- Both ceilings count **agents, not findings** — twelve `Verify Vn` under a cap of four is a breach, not thoroughness.
- The review tier scales to the **diff under review**, not `meta.json.size`, which every MR/PR of a train inherits.
- The completeness sweep compares two lists: it opens no file, and never runs in parallel with the reviewers it audits.
- `/flow:init` now writes both ceilings into `FLOW.md` with their values, even when they are the defaults.

`agents.fanout_max` has capped a parallel round since v0.31.0, and every round of `review` obeyed it.
The command still launched **29 subagents on one MR/PR** — 97 across three reviews of a single train,
which on one measured feature was the larger half of the bill. Nothing was broken; the phases simply
compose. A panel, then area reinforcements, then a coverage sweep that relaunches the panel over the
gaps, then a query duel, two blinded audits, one skeptic per ambiguous finding: each round inside its
cap, the command an order of magnitude past what anyone asked for. **A ceiling per round is not a
ceiling per command**, and three separate things were wrong at once.

**The command now has a budget.** `agents.budget_max` (empty → **12**, `0` = no ceiling) bounds every
subagent one command run launches, summed over all its rounds including relaunched ones. It is counted
*before* a round goes out, never tallied after: a round that does not fit is truncated and the
truncation reported (`4/7`); with nothing left the phase is skipped and named. So that a truncation is
deterministic rather than the model's mood on the day, **each command declares its give-up order** —
in `/flow:feat:review`: the completeness sweep, then the skeptics, then the idiom audit, then the area
reinforcements. Four phases are **never** dropped for budget, because they are the review: the built-in
`code-review`, the panel the tier selected, the query duel and the blinded contract check. A budget too
small to cover those is a misconfiguration, said in one line, and they run anyway.

**Both ceilings count agents, not findings.** The observed breach was a review with sixteen findings
launching twelve `Verify Vn` agents under a cap of four — one agent per finding, grouped in pairs where
they looked related, read as covering more ground. Handing one skeptic three findings is the intended
shape; adding agents because each finding looks cheap is not. Same rule for the sweep's relaunched
round: constrained to the named gap paths, capped, and a reviewer relaunched over the whole diff is
the phase's failure mode rather than its purpose.

**The tier was reading the ticket instead of the diff.** `meta.json.size` describes the whole work, and
in a multi-MR/PR train **every MR/PR inherits it** — so the third MR/PR of an L-sized feature, 41 lines
long, was reviewed as an L: panel, sweep, skeptics, the lot. The review now measures the diff in front
of it (≤ 150 changed lines → XS · 151-600 → S · 601-1500 → M · > 1500 → L) and runs on the **lower** of
that and the recorded size, with every size-gated step reading that effective size. A diff pointing
*higher* than the recorded size earns one line in the artifact — the work may be misclassified — not a
heavier review. The **sensitive-surface bump is applied on top and never scaled away**: a twelve-line
change to an authorization check still gets the panel.

**The sweep was the single most expensive agent in the round, doing the wrong job.** §3.5's coverage
auditor is meant to compare two lists — the diff's file paths, and one line per reviewer on what it
covered — and answer in under 150 words. Launched *before* the reviewers it audits have reported, its
only possible input is the diff itself, and then it is not an auditor but one more reviewer, reading
everything the others already read: observed at 20+ minutes while every real reviewer finished in 3-5.
It is now blinded harder and stated plainly: it runs **after** §2-§3 are consolidated, never in
parallel; it opens no file, runs no `git diff`, reads no code; an agent here still working after a few
minutes was handed the wrong job and is relaunched with the two lists alone.

**And the ceilings are visible now.** `/flow:init` never wrote `fanout_max`, so it lived only in the
command prose — a default nobody could find on the day the bill arrived. Both keys are now written into
`FLOW.md` with their values even when those are the defaults, `/flow:config` and `/flow:doctor` report
the effective numbers next to the size of the configured panel, and `/flow:config` flags a `budget_max`
smaller than the panel it would have to skip. The artifact's cost line reads `spent/budget` and lists
every phase the ceiling dropped: a phase skipped for cost and a phase that found nothing are not the
same result.

Lowering it is one line: `8` is a frugal review, `6` a cheap one, and `quality.review_depth: light`
remains the floor.

## v0.44.0 — The duel picked the best of three new queries and never asked about the old one  ·  2026-09-05

**In short**
- A **modified** query is now measured against **its own version on the merge base**, not only against the challenger's and reviewer's proposals.
- New `quality.bench_cmd` benchmarks a touched route, command, consumer or job on both sides — wall time and peak memory.
- Times are reported `min–max` across three runs, and **a difference inside that spread is "no measurable change", never a percentage**.
- The numbers reach the reviewer: a **comment** on the MR/PR, re-posted whenever a later push changes a measured path.

**The measurement table compared the wrong things.** `/flow:work:query` §4 seeds a sandbox, takes the plan, runs three times and reports rows read against rows returned — real evidence, and better than most review processes have. But its rows were *as written*, *challenger's proposal*, *reviewer's proposal*: three candidate implementations of the **new** query. There was no row for the query as it exists on `main`. So the duel answered "which of these three is best" and never "did this diff make things better or worse" — and a variant can win against its siblings while being slower than the code it replaces.

**Nothing outside queries was measured at all.** The performance agent in `review` and `validate` *reads* code: it detects N+1, unbounded queries, flush in a loop, per-iteration calls leaving the process. It runs nothing. No endpoint timing, no memory figure, no before and after for a route or a job. The only real measurement in the plugin was `/flow:work:watch`, and that runs **after deploy**, against production observability, when the code is already merged and live.

**And none of it reached the reviewer.** Every number landed in `06-review.md`, inside `.claude/work/`, which `/flow:init` offers to git-ignore and `ship` archives. The MR/PR carried prose.

**The base row.** For every query the diff *changes*, the duel measures the same query at `git merge-base HEAD <git.default_base>` — same sandbox, same seed, same three runs. A baseline on a different data set is not a baseline, and a base version that cannot be run is recorded as **not measured** with the reason, never estimated from reading the old code. New `regressed` verdict, blocking like `change` unless `03-design.md` justifies the trade. The bug chain demanded this for slowness bugs already; it now applies to any query a fix modifies, because a fix that quietly costs 40 ms is a regression whether or not the ticket mentioned speed.

**`quality.bench_cmd`** is how this repo exercises one entry point and reports time and memory, with `{TARGET}` substituted. Free text passed to the harness, like every other command key — the plugin ships no benchmarking tool and stays stack-agnostic. Empty → the phase says so once and skips, and **no timing claim is made at all**.

**The noise floor is a feature, not a caveat.** Three runs on a developer machine with containers up produce variance that reads happily as a 5% improvement. Publish those and the table is disbelieved within a fortnight — at which point the real regressions stop being read too. So: `min–max`, never a mean; a difference inside the spread is *no measurable change*; and when times overlap, the counts (rows read, queries executed) lead, because those are not noisy.

Mirrored across the opencode, Gemini CLI and Codex adapters by the generator.

## v0.43.0 — The one thing validate could not prove, it asked you to prove for it  ·  2026-09-05

**In short**
- `validate` now **drives the running app itself** over every `needs-manual` acceptance criterion, and only hands over what it genuinely could not — with the reason recorded.
- What it observed is captured under `.claude/work/<work>/evidence/`, and `ship` attaches it to the MR/PR description as before/after.
- `/flow:work:try` resolves the work behind the branch and **prints the manual test plan** once the environment is up, collecting Pass/Fail/Blocked there.
- A bug's original symptom is now re-run against the fixed app: still reproducible is a red gate, whatever the suite says.

**Everything else this phase produced was evidence the agent generated.** A named test, a green suite, a measured execution plan. `needs-manual` was the one bucket where the evidence was the *user's*, taken on the agent's word about what to go and look at — while a browser automation tool or a simulator sat unused on the same machine. New §3.5 exhausts that first: read `quality.functional_check` (or whatever `/flow:doctor` detects), drive the criterion's given/when/then, and record `proven-by-agent`, `needs-manual` **with the reason**, or a failure that blocks the gate exactly as a failed manual check does.

**Reading the code and concluding it must work is `needs-manual`, not proven.** The same rule the data-access duel already applies to an unmeasured plan, and the only thing that makes the new status worth anything.

**`ship` stops describing the result and shows it.** The description carried *Steps to test it* and a collapsed technical block — a reviewer meant to approve with full context and usually without reading code got instructions to reproduce, never the result. `## Evidence` now sits between what changes and how to test it, one entry per criterion, before next to after. Files are **uploaded to the forge**, never linked by a `.claude/work/` path that is git-ignored and renders as broken text for everyone else; when no upload route exists the section survives as a table and the stop says so.

**`try` stopped running blind.** `validate` §4 tells you to go run `/flow:work:try`, and `try` knew nothing about the work: it switched the checkout, re-synced, and left you to come back and ask for the plan again. It now finds the work by branch and prints what is already written — the `needs-manual`/`unproven` criteria in their given/when/then wording, or the acceptance criteria when `validate` has not run yet, or the reproduction steps for a bug — and offers to collect the verdicts into the validation artifact. `--back` closes the loop with what was verified and what is still open.

**A bug fix now has to survive its own reproduction.** `bug:validate` §2.5 re-runs the minimal reproduction from `02-diagnose.md` against the fixed code. The before was captured when the failure was first reproduced — the one moment it exists — so a bug fix ships with the pair that *is* the argument.

Two new `quality` keys: `functional_check` (how to drive this repo's app) and `evidence` (`on` by default; `off` disables capture and attachment). Both empty-safe: with nothing available every criterion stays `needs-manual` and you verify it exactly as before.

Mirrored across the opencode, Gemini CLI and Codex adapters by the generator.

## v0.42.0 — Every phase knew what it was choosing not to do, and told nobody  ·  2026-09-05

**In short**
- Work a phase deliberately parks — a neighbouring defect, an out-of-scope piece, an unmitigated risk, an unchecked edge case, a postmortem's prevention actions — is now a **record in `meta.json`**, not a line in an artifact that gets archived unread.
- `ship` triages the whole set **once**, at the end: *do it* · *not worth it* · *later*. Accepted ones get their tracker issue opened and an offer to start.
- Whatever is still open when the MR/PR is created is **named in its description**, so a reviewer sees what was consciously left out.
- `status`, `daily` and `next` surface the undecided ones — **including from `_archive/`**.

**"Note it as an idea for a separate ticket" appeared in six places and opened nothing.** `build` §2.4 sent it to a section of `05-implementation.md` nothing ever reads again — `ship` opens only that file's Brief. `design` wrote *Identified risks* that appeared in no other command. `validate` left `[ ]` edge cases and *Open risks* that `ship` never surfaced. `bug:validate` listed *other bugs detected* that `bug:ship` opened the file past. `postmortem` ended by literally saying *propose opening separate tickets (not done in this flow)*. And `plan` said *out of scope — idea for a separate ticket* **in the chat**, writing it nowhere at all: the one deferral that left no trace to find.

All of it inside `.claude/work/`, which `/flow:init` offers to git-ignore, and under `_archive/` the moment the work ships. The decision to not widen the diff was right every time. Everything after it was missing.

**The mechanism already existed, in one place.** `bug:fix`'s *Areas with similar risk* is the only deferral in the plugin that made the whole journey: written at `fix`, checked at `validate` for the same active symptom, published by `bug:ship` in the MR/PR description. That is the model this release generalises — no new idea, just the same one applied to the other six.

**`meta.json.followups[]`** (flow-core §7) carries `id`, `kind` (`prevention` · `audit` · `out-of-scope` · `risk` · `edge-case` · `other-bug`), `title`, `why`, `source`, `status`, and the `ticket`/`work` it turned into. The artifact keeps its human-readable section with the `F<n>` id in front of each row, so prose and record cannot drift.

**Nothing is asked when the note is written.** Mid-build is the worst moment to judge whether a neighbouring defect deserves a ticket, and a question there is exactly the interruption `guided`/`auto` exist to prevent. The triage happens once, at `ship`'s Close, batched up to four per question, with `title` and `why` as the entire prompt. *Later* keeps it open and visible; *not worth it* is recorded and never asked again. **Creating the tracker issue for an accepted one is outward-facing, so it asks in every mode**, `auto` included — the same category as the MR/PR gate.

**A work started from an accepted follow-up records `meta.json.origin`**, carries the recorded *why* into `01-context.md` instead of re-deriving it, and closes that entry when it reaches `done`.

Mirrored across the opencode, Gemini CLI and Codex adapters by the generator.

## v0.41.0 — The pull request said merged, and the branch it merged into was already gone  ·  2026-09-05

**In short**
- A stacked MR/PR whose parent is merged first lands its content **nowhere** — the forge says merged, the base branch never receives a line. `ship` now checks for it, at the Close and before the train moves on.
- The recovery is written down: re-target the child at `git.default_base` and rebase (hard gate), or, when it already merged into the dead branch, recover it as a fresh MR/PR.
- Confirming a merge now verifies the **tree**, not the badge: `git ls-tree` on the base for a path the MR/PR creates.
- `/flow:work:resume` and `/flow:work:green` check the same thing — a dead target branch is the one blocker a forge reports as green.

**PR 141 was merged into a branch `main` no longer descended from.** It targeted its parent branch in a train; PR 139 squash-merged that same parent into `main` **34 seconds earlier**, which replaced its commits with one new sha and left the parent branch off the base's history. GitHub marked 141 merged — and it was, into a branch that had stopped mattering. A whole decision-record entry and its guard were simply absent from `main`, and nothing surfaced it until somebody read the tree by hand.

**The train logic covered the wrong direction.** `/flow:feat:ship §6.2` already builds the next MR/PR of a train without waiting for the current one to merge — deliberately, so a train is not held back by review latency. What it never said is what to do when the **parent becomes mergeable before the child**. New §6.2.1: while a stacked MR/PR is open, check that its parent is still an ancestor of `git.default_base`; parent still open → the child merges first or is re-targeted before the parent goes in; parent already merged → re-target at the base and rebase (a force-push, so a hard gate in every autonomy mode); child already merged into the dead branch → recover it as a new MR/PR against the base, mark the old entry `superseded`, and say plainly what was missing and for how long.

**The window to fix it closes when the parent merges.** Merging the parent with `--delete-branch` deletes the child's target branch and the forge auto-closes the child — and a closed PR cannot be re-targeted, so a one-command fix turns into a new MR/PR and a lost review thread. §6.2.1 says to re-target first, and carries the fallback for when `gh pr edit --base` refuses (it fails with a GraphQL error on repos carrying the classic projects field): the REST API, on an open PR.

**A merged badge is not the tree.** Every confirmed merge in `ship` now asks git whether a path the MR/PR creates actually exists on `git.default_base`, and refuses to record `merged` when it does not. It is one command, and it is the only thing that would have caught this.

**Same check where a stale train is met again.** `/flow:work:resume` runs it in the repo-state block — the parent is most likely to have merged while you were away — and `/flow:work:green` captures it as a blocker row, because a dead target branch is precisely the state the forge does not report: mergeable, green, and worthless.

Mirrored across the opencode, Gemini CLI and Codex adapters by the generator.

## v0.40.0 — The flow told its agents what to read, never what to send back  ·  2026-09-05

**In short**
- Every brief a command writes itself now ends with a **report contract** — a word cap and a shape — because a report too long for the harness to carry is thrown away in transit and reaches the parent looking exactly like an agent that did nothing.
- Agents that produce volume (code, tests, a translation) are told **the file is the deliverable**, saved piece by piece, and the file is what gets verified.
- A fan-out now has a **deadline**: the harness signals an agent that finishes and never one that stops advancing, so every stop of a command checks the round it launched.
- Two new `agents` keys: `report_max_words` (empty = 250) and `stall_after_minutes` (empty = 25).

**Seventeen subagents, and not one delivered its report on its own.** In a single long session driven end to end with `/flow:feat:*`, four agents answered only when asked directly — fifteen minutes late — two more answered three hours late (with the best findings of the delivery, three real defects), and three produced nothing at all. The delivery itself took 73 minutes; the session spent another three hours waiting for reports that were never coming. Nothing tells a parent that a wait is futile.

**The truncation is invisible from the parent's side.** Claude Code discards a subagent result over ~16 000 characters and hands the parent a placeholder saying so. The agent finished, the report was written, and what arrives is indistinguishable from silence. Six of the seventeen hit exactly this, and every one of them had an uncapped brief. A stronger model makes it worse, not better: it writes more, so it truncates sooner.

**The flow already prevented this everywhere it wrote the prompt itself.** The briefs this plugin spells out — in `review`, `plan`, `design`, `investigate`, `brainstorm`, `query` — carry caps of 150 to 600 words, and not one agent launched from them failed. Every failure came from the places where the flow hands the pen to the calling agent and says nothing about the answer: the reviewer panel in `feat`/`bug` `review`, the delegated pieces in `build`, the testing and performance agents in `validate`, the design subagents in `design`. The rule was already the flow's; it just stopped at that boundary. It now lives once in **flow-core §6** and each of those steps points at it.

**Bulk work belongs on disk, not in a context.** One agent spent an hour on a 700-line chunk without touching a file while three siblings with larger chunks finished in twenty minutes each; when it was stopped, everything it had done was gone, because no brief had said the file was the deliverable. `build` now names the path the agent writes, requires a save after each finished piece, and verifies the artifact rather than believing the report.

**A stall raises no event.** The harness reports completion and never a stop, so a stuck round stays invisible unless somebody looks — which, in an unattended run, nothing prompts the parent to do. `flow-core §6` puts a deadline on every fan-out: record what the round should take, check it at **every** stop of the command, and stop, split and relaunch anything past `agents.stall_after_minutes` with nothing written to its path. An agent that went idle with an empty result is asked for it once before being dropped — in this session that question was worth three defects.

`stall_after_minutes: 25` is a first guess from one session and should be revisited once there are numbers from more. Mirrored across the opencode, Gemini CLI and Codex adapters by the generator.

## v0.39.0 — `init` only knew the stacks its author had used  ·  2026-09-02

**In short**
- `/flow:init` now detects Gradle/Maven (Android, Kotlin, Java), .NET (`*.sln`, `*.csproj`, EF Core migrations), Xcode/SwiftPM and Flutter, and proposes their test, lint, style and build commands.
- Multi-stack repos (a backend plus a mobile client) get one chained command per key, and `init` says so.
- The template's `quality` examples and the auto-discovery notes in `build`, `fix`, `review`, `config` and `doctor` name those stacks too.

**The flow was stack-agnostic; its wizard was not.** Nothing in the commands depends on a language — every quality gate is a command read from `FLOW.md` — but `/flow:init` only looked for a Makefile, npm, composer, pyproject, Cargo and go.mod, so an Android or C# repo got an empty `quality` section and a question, and lost the "auto-detects, you confirm" experience the wizard promises. It now recognises Gradle and Maven, .NET solutions and projects (with EF Core migrations raising the pre-deploy gate like Doctrine does), Xcode projects and Swift packages (asking for the scheme and destination when there are several), and Flutter. `/flow:doctor` checks those wrappers and binaries the same way it checks `make` targets.

Also: the push-guard test assumed a git identity, which a CI runner does not have — its throwaway repo could not commit, so every BLOCK case passed for the wrong reason and the first CI run went red. The test now sets its own identity.

## v0.38.0 — The flow asked for one product where it needed a role  ·  2026-09-02

**In short**
- New `knowledge` section in `FLOW.md`: four roles (`search`, `stage`, `read_staging`, `save`) filled by any MCP tool, CLI or skill — domain-memory, codegraph, a search over `docs/adr`, or whatever comes next.
- Every command names the role, never the product; an empty role degrades (no lookup · finding stays in the artifact · artifacts are the staging · `KNOWLEDGE.md` instead of a store).
- `search` accepts several providers, consulted in parallel; `knowledge.timeout_s` replaces the fixed 2 s.
- `domain_memory.enabled: true` keeps working as a legacy alias; `/flow:init` detects knowledge MCPs and proposes the mapping; `/flow:doctor` and `/flow:config` resolve the roles.
- `/flow:save-knowledge` works without a store: it appends to `KNOWLEDGE.md` at the repo root.

**Twenty-one commands named `mcp__domain-memory__*` by hand.** The flow only ever needed four operations from a knowledge store — look something up, note a finding, read what was noted, consolidate it — and one product's tool names were written into every step that used them, gated by one boolean. A team on `codegraph`, or on a memory server that does not exist yet, had nothing to fill in. The `knowledge` section names a tool per role, the commands say `knowledge.search` where they said the tool, and the resolution rules live once in flow-core §0.

**Only `search` buys anything on its own.** The other three roles exist for stores with a staging notion. With them empty nothing is lost: the finding that would have been staged is already in the phase artifact, `ship` and `postmortem` read the artifacts, and `/flow:save-knowledge` appends to `KNOWLEDGE.md` (asking once before creating the file, in every mode). `search` takes a list, so a repo can consult domain-memory for the business and codegraph for the structure in the same call.

**Nothing existing breaks.** `domain_memory.enabled: true` with no `knowledge` section resolves the four roles to the domain-memory tools, and the template keeps the key under a "legacy alias" heading. `/flow:init` stops writing it: it looks at the MCP tools exposed in the session, proposes the domain-memory mapping when those are there, any other search/knowledge/memory/graph tool as an extra `search` entry, and a `rg` over `docs/adr` when there is a folder and no MCP. `/flow:doctor` checks each configured role is reachable this session and suggests the new section when it finds the alias.

Mirrored across the opencode, Gemini CLI and Codex adapters by the generator; the legend line about the MCP now speaks of `knowledge.*` roles.

## v0.37.0 — The same rules were copied eighteen times, and the mirrors by hand  ·  2026-09-02

**In short**
- The shared rules (autonomy, gates, stop header, `panel.json`) live once in the `flow-core` skill, loaded once per session; every command was cut to its contract (~50% shorter).
- New `00-summary.md` handoff (≤15 lines) read first by every phase; artifacts open on demand. `/flow:init` writes a compact `FLOW.md` and offers to ignore `.claude/work/`.
- New `/flow:next` entry point; `quality.review_depth: light`; every review prints its cost line; `/flow:news` shows the "In short" bullets by default.
- The opencode / Gemini / Codex mirrors are generated by `script/adapter-build.py`; CI runs the preflight, the smoke test and both hook tests on every push.
- New docs: `CONCEPTS.md`, `PHILOSOPHY.md`, `DESIGN.md` (the rationale that left the prompts), a generated key table in `CONFIGURATION.md`; README rewritten around a quickstart.

**Every phase command carried the same 12 KB preamble.** Eighteen copies of the autonomy modes, the hard gates, the stop header and the `panel.json` spec — 3k tokens re-injected at every phase, so a chained `auto` run paid for them seven times, and a change to the panel spec had to land in eighteen files. They now live once, in `plugins/flow/skills/flow-core/SKILL.md`, and each command opens with one line pointing at it. The preflight refuses a command that carries a copy again.

**Contract, not justification.** Every rule in the commands came with the incident that motivated it, what would go wrong without it, and an example. That is worth keeping — for people. For the model it was tokens: the 33 commands weighed 667 KB. They were rewritten as numbered steps and tables, every rule, gate, default, artifact schema and section number intact (other commands cross-reference them), and the reasoning moved whole into `docs/DESIGN.md`. The commands are roughly half their size; the behaviour is the same.

**Phases read everything, every time.** "Read all prior artifacts" was the first line of every pre-flight. Each work now carries `00-summary.md` — what the work is, size and current MR/PR, the decisions that stand, the contracts and where their literal shape lives, what is pending — overwritten whole at every Close, and each phase names the one or two artifacts it still opens in full. `start` writes the first one; works started before this rule read as before and get one at their next Close.

**`FLOW.md` was read at every step, comments included.** The template is 239 lines, 144 of them comments, and `/flow:init` copied it. `init` now writes only the keys you set, one line each, with a pointer at the shipped template for the rest. It also asks whether to git-ignore `.claude/work/` (recommended) next to `FLOW.md`, and `.worktrees/` when worktrees are on.

**`/flow:next`.** Thirty-three commands and no first one to type. `next` looks at the repo and routes: no `FLOW.md` → `init`; a work on this branch → `resume`; otherwise `status` or `start`. Read-only, one `AskUserQuestion`, then it hands over.

**A review now says what it cost.** `quality.review_depth` gains `light` — the built-in `code-review` alone, no panel, no skeptics; a sensitive surface still gets the proportional tier. Whatever the tier, `06-review.md` and the stop header carry one cost line: subagents launched, reviewers · reinforcements · skeptics, tier and effort.

**The adapters are build output.** 1.7 MB of opencode, Gemini and Codex mirrors were condensed by hand — 10 to 25 % shorter than the originals, and the source of the last three patch releases. `script/adapter-build.py` now generates every mirror and an `adapters/<harness>/CORE.md` from the plugin: wrapper per harness, invocation prefix, `{{args}}`, the pointer at `~/.claude/flow/CORE.<harness>.md`, and a short legend mapping the Claude Code primitives the prose names to what that harness has. `adapter-new.py` and the parity exceptions are gone; `check.py` asks the generator whether anything is stale. `install.sh` copies the core file and the manifest alongside the changelog.

**There is CI now.** Wiring it up found that `script/tests/push-guard.sh` had its worktree block pasted twice, once before the throwaway repo existed, and never exited non-zero on a failing case — so it printed FAIL lines and reported success. Both fixed; 33 cases, exit 1 on any failure. `.github/workflows/preflight.yml` runs `check.py`, the whole adapter smoke test, both generators' `--check`, the push-guard cases and a new test for the update notice hook on every push and pull request. `RELEASING.md` said "there is no CI here"; it no longer does.

**Docs for someone who just arrived.** The README opens with what it is, three commands and a diagram; the argument moved to `docs/PHILOSOPHY.md`; `docs/CONCEPTS.md` is the glossary; `docs/CONFIGURATION.md` carries a key table generated from the template so the two cannot drift. Every changelog entry, this one included, starts with an "In short" list, which is what `/flow:news` prints unless you ask for `full`. Commands declare `argument-hint` for autocomplete and, the read-only ones, `allowed-tools`.

## v0.36.0 — The review said yes to code that had already changed  ·  2026-09-01

**In short**
- `review` and `validate` write `reviewed_sha`/`validated_sha` to `meta.json`; `ship` stops when `HEAD` moved past them.
- `/flow:work:respond` rounds are capped by new `quality.respond_max_rounds` (empty = 3, `0` = no ceiling).
- New `/flow:doctor`: read-only check of tools and auth, agents, MCP, hooks, base branch, worktrees, fan-out tool.
- New `script/adapter-smoke.py` and `script/adapter-new.py` check and generate the adapter mirrors per harness.
- README, `/flow:work:README` and `/flow:feat:start` name the change that belongs outside the flow (edit-and-commit).

Five gaps closed at once, four of them the same shape: a rule the flow states, and nothing that checks the rule still holds by the time it matters.

**A review that had passed was a review of *some* tree, and `ship` never asked which one.** The gate read `review` in `phases_done` — a phase name, which records that a review *happened* and cannot record what it looked at. So the honest sequence `review` → a few more commits → `ship` pushed code no reviewer had ever seen, with the gate reporting itself satisfied; in a train, where an MR/PR can sit reviewed for days before its turn, the window was as wide as the queue. `review` and `validate` now write `reviewed_sha` and `validated_sha` into `meta.json` (work-level and per MR/PR) **only when the phase actually advances** — a review that ended in blockers reviewed nothing that stands — and `ship` compares them against `HEAD`. A mismatch is judged by **what the delta touches**, never by its size: test files and the work's own folder are the normal order of this flow and pass with a note in `06-review.md`; anything else stops and asks in **every** autonomy mode, offering a re-review scoped to `<sha>..HEAD` rather than the whole branch. Absent shas — every work already in flight — are not a mismatch: one line, and it continues.

**`/flow:work:respond` could argue with a reviewer for ever.** The loop had no ceiling: each round appended to `08-feedback.md`, and a round that restated the previous one looked exactly like progress. Now the round count lives in `meta.json` (`respond_rounds`, per MR/PR) and is checked **before** the round starts, against the new `quality.respond_max_rounds` (empty = 3, `0` = no ceiling). At the ceiling the command stops in every mode and hands back the three things a human needs to break the tie: which threads are open and about what, what each spent round already tried, and the one sentence the two sides do not agree on. And a reply that repeats an earlier round's position with no new evidence escalates immediately instead of spending the rest of the budget.

**New: `/flow:doctor`.** `/flow:config` reads the configuration; nothing read the world it assumes. So the failures arrived mid-phase: the git host CLI *installed but not authenticated* — which passes every presence check — discovered at `ship`, with the work finished; an agent named in `FLOW.md` that does not exist on this machine discovered never, because the review panel just runs with fewer reviewers and still reports a clean pass; a push guard that lost its executable bit, whose only symptom is a push to `main` that nobody stopped. `/flow:doctor` checks tools and their auth, agents, MCP reachability, hooks and their bit, base branch and worktree sanity, and the harness's fan-out tool. Read-only, quiet on success, findings ordered by what they cost — the ones that fail open and silently first — each with its fix on the same line. `/flow:config` §3 stopped duplicating the half it did badly and points here instead.

**The adapter mirrors are now checked for being *usable*, not just present.** Parity asked whether a mirror existed; freshness asked whether it was older than its command. Neither could catch the mirror that is present, current and unusable — wrapped in a format its harness does not read, or teaching the *other* harness's invocation prefix, which hands the user a command that does not exist. `script/adapter-smoke.py` checks the wrapper per harness (opencode frontmatter · Codex none · Gemini TOML), the prefix throughout the body, and that every command and path cited exists; its static half runs inside the preflight. Its second half executes `adapters/install.sh` against a throwaway `HOME` and verifies the files land where each harness looks, changelog included — with none of the three harnesses installed. `script/adapter-new.py` generates a new command's three mirrors mechanically (right place, right wrapper, prefix rewritten in either direction) with the body marked for hand-condensing, and `--from` wraps a body condensed once for all three; both were used to add `/flow:doctor` in this release. The README's warning is narrower and truer now: verified on paper, still never executed inside opencode, Gemini or Codex.

**And it now says when *not* to use it.** The size dial prunes phases; it never said "this is not a work at all", so XS — four commands, a branch, a folder — read as the floor. `README.md`, `/flow:work:README` and `/flow:feat:start` now name the change that belongs outside the flow (one sentence, one file, no review, and the suite either passes or it does not) and offer the edit-and-commit alternative instead of opening a work, in every mode. It goes back to being a work the moment it needs a ticket, or someone else has to understand later why it was done, or it touches a schema, a contract, or anything with a rollback story. Ceremony that has not earned itself is not rigour; it is how a process gets abandoned.

## v0.35.1 — The guard read the branch from the wrong directory  ·  2026-08-24

**In short**
- The push guard judges the directory the push runs in (`git -C`, `cd`); pushes from worktrees are no longer blocked.
- Paths named after the main branch (`.worktrees/main`) are not read as refspecs.
- Fourteen new cases in `script/tests/push-guard.sh`.

**Pushing from a worktree was blocked, and worktrees are what this plugin tells you to use.** The push guard's first check read `HEAD` wherever the hook happened to run — the session's directory — and refused the push if that said `master`/`main`. Under `worktree: always` the main checkout stays on the main branch by design while the work branch lives in `.worktrees/<branch>`, so every legitimate `git push -u origin HEAD` from a worktree was refused, and the reason it gave named a branch nobody was pushing. The only ways out were moving the session into the worktree or having you run the push by hand — an agent stopping to ask for a push is the failure this hook was supposed to prevent, not cause.

The check now resolves the directory the push actually runs in: `git -C <path>` aims one push, `cd <path>` moves everything chained after it, and both compose the way the shell composes them. Checks 3 and 4 read that directory too, so `--all` sees the right refs and a blind push is judged against the *worktree's* upstream instead of the main checkout's. A path only a shell could resolve (a variable, a glob, `~`, `-`) leaves the directory where it was, and a `cd` behind `||` — which may never run — is not trusted: both land on the session's checkout, the one most likely to be sitting on the main branch, so an unreadable command errs towards refusing.

What still blocks is unchanged, and the guard did not get looser: a bare `git push -u origin HEAD` from a checkout that really is on the main branch is refused exactly as before, and so is `cd <worktree> && git push origin HEAD:master`. New in the strict direction: a worktree whose *path* is named after the main branch (`.worktrees/main`, a clone in `~/src/master`) no longer trips the loose-token check on its spelling — a directory name is not a refspec. Fourteen new cases in `script/tests/push-guard.sh`, including the session directory arriving in the hook event rather than being inferred.

## v0.35.0 — A fix was Done before anyone had merged it  ·  2026-08-19

**In short**
- `/flow:bug:ship` and `/flow:feat:ship` ask for merge confirmation before `phase: done` and `tracker.done_cmd`.
- Bug size tables route `fix → validate → review`; M lists `ship`, and `bug:ship` requires the postmortem on M.
- `/flow:bug:start` follows `git.branch_pattern` and registers the GitHub linked branch.
- The push guard strips flags (`-f`, `--force-with-lease`), refuses `--all`/`--mirror`, and blocks when `jq` is missing.
- Preflight checks mirror freshness via git, JSON parsing, hook exec bits and preamble copies; new `RELEASING.md`.

Three audits over the tree — commands, tooling, docs — found the same shape of defect in three places: a rule stated in one file and contradicted in another, where nothing checked which one was true.

**`/flow:bug:ship` closed the ticket when it opened the MR/PR.** Its Close set `phase: "done"` and ran `tracker.done_cmd` immediately after creating the request, so on Jira or Linear the ticket moved to Done while the fix was still waiting for its first reviewer. `/flow:feat:ship` had always asked for merge confirmation first, and the template said `done_cmd` runs when a work "SHIPS **and is merged**" — the bug flow was the odd one out. Both flows now ask once, and `phase` stays `ship` until the answer is yes: `green`, `respond` and `clean` all read that difference, and a work parked at `done` with an open MR/PR sends all three at the wrong target. The single-MR/PR case in `feat:ship` had the same silent gap ("once merged" with nothing that ever asked) and is closed too.

**The bug flow told you to review before validating.** The size tables in `/flow:bug:start` and `/flow:work:README` routed S through `fix → review → validate`, while `/flow:bug:review` refuses to run without `validate` in `phases_done` for anything S or larger. Following the table walked you into the gate. The tables now say `fix → validate → review` — the regression test is what proves the fix, and a review that has not seen it green is reviewing a claim — and M, which the tables always routed through postmortem, now also lists `ship`, which it had been missing. `bug:ship` requires the postmortem on M as well as L, matching what `bug:review` suggests.

**A fix branch ignored the repo's own branch convention.** `/flow:bug:start` hardcoded `$ARGUMENTS-fix-slug` instead of reading `git.branch_pattern`, so a fix branch did not match what the team greps for and, on trackers that link by branch name, never reached its ticket. It follows the pattern now (empty → `{PREFIX}{TICKET}-{slug}`, a default the template had never stated) and registers the GitHub linked branch like `feat:start` does — the link that survives a train, where a `Closes #N` in the body does not.

**`git push --force` walked through the guard written to stop it.** The hook's blind-push check required the command to *end* in `git push [origin]`, so any flag at all — `-f`, `--force-with-lease`, even `-v` — pushed the match off the end and the push went to the main branch. It now strips the options, sees whether a refspec was actually named, and applies the upstream check whenever one was not; `--all` and `--mirror` are refused outright. And when `jq` is missing the hook no longer waves every push through in silence: it blocks and says why. Twenty cases exercised, including the four flag forms that used to slip past.

**The preflight now reads content, not just filenames.** Adapter parity checked that a mirror *existed*, so an adapter could sit five versions behind and pass — the failure this repo is most exposed to, with 14k hand-condensed mirror lines and no generator. It now asks git: a plugin command newer than its mirror, or edited in the working tree while the mirror is untouched, fails. Deliberate exceptions live in `script/adapter-parity.exceptions`, scoped to one sha each so the next real edit expires them. Also new: every tracked `.json` must parse (`hooks.json` included — nothing but the loader reads it), hooks must keep their executable bit, orphaned adapter files are reported, the 18 copies of the shared phase preamble are compared against each other, and retired `panel.json` vocabulary is refused anywhere in the tree.

**One panel vocabulary instead of two.** Seven commands still taught `Right now:`, `Waiting on you:` and grouping the MR/PR train `under Left` — labels the panel's reader does not know, so those lines quietly lost their column, and a layout `/flow:work:README` explicitly calls wrong. All of them now use `Now` / `Next` / `Decision` with the marks the reader actually reads. The check above is what keeps the third generation from appearing.

Smaller, same theme: `docs/CONFIGURATION.md` is no longer cited from inside commands (it does not ship with the plugin — they point at `FLOW.md` and the bundled template instead); `TaskCreate`, `ScheduleWakeup` and `Monitor` name their fallback for harnesses that lack them; a Stripe-specific skill and "load the project skills" became stack-agnostic; `feat:ship §6.2` had a paragraph wedged between two bullets of the same list; `design`, `investigate` and `status` pointed at section numbers and an artifact filename that had moved; `bug:review` reports the quality gates it runs; the domain-memory timeout sentence reads the same in all 22 commands; reinstalling an adapter now removes the commands upstream deleted, and `install.sh` says so when Codex ignores a `project` scope it has no directory for.

Docs caught up with all of it: the plugin README no longer advertises a `review` config section that never existed or four git hosts flow does not support, the root README has the bug flow in its real order and the fifth hard gate it had been omitting, and the release procedure — until now only in the maintainer's head — is written down in **`RELEASING.md`**, together with every convention the preflight enforces and why.

Mirrored across the opencode, Gemini CLI and Codex adapters.

## v0.34.0 — The plugin was handing out models it did not own  ·  2026-08-18

**In short**
- New `models` section in `FLOW.md`: `study`, `code`, `test`, `review`, `workers`; empty = the model you launched with.
- For steps the main agent runs itself, a differing configured model is reported in one line, never enforced.
- A named `agents.<role>` agent keeps its own model; the keys apply to improvised agents and fan-out workers.
- `/flow:config` prints the resolved model map; `/flow:init` writes the section empty and does not ask about it.
- The hardcoded opus/sonnet lines in `/flow:work:README` and `/flow:feat:review §3.5` are removed.

Two lines in this plugin picked models for you. A bullet in `/flow:work:README` split the work between "opus" and "sonnet" by judgment level, and `/flow:feat:review §3.5` launched its completeness critic with "(opus model — this is judgment, not tracking)". Both were wrong in the same three ways. **No command applied them** — not one `Agent` call in twenty commands ever passed a model, so the bullet described a policy that existed only in prose. **The names are not portable**: the same commands run on Codex, Gemini CLI and opencode, where `opus` means nothing, so a plugin that ships one vendor's tiers is lying to three of the four harnesses it claims to support. And **it is not the plugin's call**: which model is good at what changes every few months, differs per account and per budget, and belongs to whoever pays for the tokens.

**`models` in `FLOW.md`, five keys, by what a step does.** `study` (start, brainstorm, design, plan, diagnose, investigate, postmortem) · `code` (build, fix, green) · `test` (validate) · `review` (review, query, respond triage) · `workers` (the parallel fan-out rounds only, so breadth can be made cheap without touching the rest). Every key is empty by default and **empty means the step runs with the model you launched the command with** — a repo that ignores the section behaves exactly as it did before it existed. The values are free text passed straight to the harness: flow does not validate a model name, does not rank models, and never picks one.

**Two limits, stated instead of glossed over.** An agent **cannot switch its own model**, so for the steps the main agent performs itself — reading the ticket, designing, and writing the code (`build`/`fix` are single-thread on XS/S/M by design) — a configured value is *reported, not enforced*: when it differs from the running model, the phase handoff says so in one line with the command that fixes it, records it in the artifact, and **continues**. Making that a gate was the tempting version and the wrong one: a stop at every phase boundary demanding a `/model` is individually defensible and collectively turns an unattended run back into an attended one, which is the exact degradation the never-ask list in the phase preamble exists to prevent. And a **named agent keeps its own model** — when `agents.<role>` points at a real agent, that agent's own definition decides, because a setting must not be overridden from two places; the keys apply where flow *improvises* the agent and to the fan-out workers.

**Which model runs where is read, not inferred.** The keys are named by kind of step, and which step falls under which key lives inside the commands — so `/flow:config` now prints the resolved map: key, value, the commands it covers, a mark on the two whose steps the main agent performs itself, and who decided each one. `/flow:init` writes the section empty and does **not** ask about it unless you bring up models first.

Mirrored across the opencode, Gemini CLI and Codex adapters, where all three declare a subagent's model in the subagent's own definition rather than at the call site — each adapter's `PRIMITIVES.md` now says where, and says plainly that the conductor's own model is beyond reach there too.

## v0.33.0 — Ten lines about a class nobody had opened  ·  2026-08-18

**In short**
- Stop bodies are a one- or two-line headline plus two to five one-idea bullets; ~10 lines is a ceiling, not a target.
- Stops describe what changed for the software's user; a class or error code appears only when a decision needs it.
- Mechanics go to the phase artifact; a technical question still gets a full technical answer.
- Both rules live in the shared Reporting preamble, inherited by all 18 phase commands and the adapters.

v0.26.0 gave every stop a header: ticket, size, phase, `MR #n of N`, the plan state, one line of what just finished, one line of what is needed from you. That fixed the **order** of a report — you no longer had to read to the end to find out where you were. It did not fix the other two things that make a stop unreadable to the person it is written for.

**The ten-line limit turned out to be a ceiling, not a shape.** "At most ~10 lines of body" is satisfied perfectly by ten lines of paragraph, and ten lines of paragraph are still a wall of text — subordinate clauses, a "for context" opening, a recap of what the previous stop already said. Nothing in the contract asked for short lines, so nothing produced them. The body is now a headline of one or two lines and then two to five bullets, one idea each, and the limit is stated as a ceiling rather than a target.

**And nothing in it asked for the right altitude.** The only rule about wording was `Zero-context`, which says that when a class or method appears it carries four to six words of what it is. That rule assumes the identifier belongs there. Usually it does not. When the agent is the one writing the code, the human on the other side of the stop is doing product — deciding what the software should do, for whom, and what it must not break — not archaeology on a diff they have not read. Ten lines about `AttachmentUploader` are a report about the agent's afternoon; *"attachments over 25 MB no longer break the send — they upload separately and the mail carries a link"* is a report about their software. So the body now speaks in the language of what changed for whoever uses this thing, and a class, file or error code earns a line only when the user has to **decide** about it, asked something technical, or named it first. The mechanics are not lost — they go where they were always more useful, the phase artifact.

**What this is not.** It is not a licence to answer shallowly. The two rules govern the report the flow writes *unprompted*, at a stop; a technical question still gets a technical answer, at whatever length the subject needs.

Both rules sit in the shared **Reporting** preamble, so all 18 phase commands inherit them, and mirrored in the opencode, Gemini CLI and Codex adapters.

## v0.32.0 — The query passed every gate; nobody read its plan  ·  2026-08-18

**In short**
- New `/flow:work:query`: states the query's facts, runs a blinded challenger over twelve failures, judges by numbers.
- Verdicts are `ok` / `change` / `schema-follow-up` / `unresolved`.
- `feat:review` §3.6 and `bug:review` §3.5 run the duel for any query change, at any size including XS.
- `feat:design` gains an Access paths table; `build`, `validate` and `bug:investigate` record or measure plans.
- `work:respond` gets thread category `G`; new optional `data` section in `FLOW.md` (`explain_cmd`, `volumes`, …).

A query shipped through `design`, `build` and a full `review` panel, and not one of those gates ever looked at an execution plan. A human reviewer did, in a comment: *"why is the limit in the code and not in the query?"*. The flow answered from theory — the bound is per key, a global `LIMIT` cannot express that, the ORM's query language has no window function — which was all true and all beside the point. When someone finally built a data set and ran `EXPLAIN`, the cost was somewhere else entirely: two tables joined on columns with **different character sets**, so the join could not use an index and the engine scanned 63,000 rows to return fifteen. 449 ms. The same defect was already sitting in a neighbouring query that had been in production for a year, and the shape that finally won was the one the flow had dismissed as obviously worse — one small indexed query per key.

Three separate failures, and none of them is a reviewer being careless.

**A query's cost is invisible to reading.** Correctness is in the code; cost is in the plan, and the plan depends on facts that appear nowhere in the diff — which index exists, in what column order and **direction**, the type and collation of both sides of a join, how many rows a key really has. A mixed-direction `ORDER BY` (`a ASC, b DESC`) over a single-direction index does not half-use it: it sorts the whole result set. Join keys with different collations lose the index entirely. Both are invisible to tests too — same rows, same assertions, green suite, collapsed plan. So no amount of reviewer attention finds them, and a plausible sentence in the design makes the reviewer stop looking sooner.

**New: `/flow:work:query`, the query duel.** A standalone, repeatable command that puts one query on trial. It states the facts first (call site and frequency, filter, order with direction, bound and whether it is per key or global, both sides of every join with their real types and collations, heavy columns, rows per key **and where that number came from**, and the indexes that actually exist — read from the schema, never the ORM mapping). Then a challenger **blinded to the design's rationale** attacks it over twelve classic failures, each attack required to name the data scenario that triggers it. Then the main agent judges, under three rules: **no number, no win** (an unresolved point is recorded unresolved, never split in prose), **no dogma in either direction** ("N small queries is an N+1" and "one batched query always wins" are both preferences until measured), and **the objector's variant gets measured next to yours** — especially when your theory says it will lose. Verdicts are `ok` / `change` / `schema-follow-up` / `unresolved`, and the last one is a real verdict, not a failure to produce one.

**Wired into the phases that let it through.** `feat:review` §3.6 and `bug:review` §3.5 run the duel whenever the diff adds or changes a query, at **any size, XS included** — it is not a depth tier but a category no other reviewer owns, and a one-line change to an `ORDER BY` is exactly the change whose cost is invisible. `feat:design` gains an **Access paths** table (filter, order with direction, bound, rows per key, and the index that supports it) so a missing index is a decision taken when adding one is still cheap. `feat:build` records the plan as the query is written. `feat:validate` measures against real volumes, because a green suite proves rows and never plans. `bug:investigate` treats slowness as a plan problem until proven otherwise — and notes that several of its causes leave the code untouched, where `git blame` cannot find them.

**`work:respond` gets a new thread category, `G`, and one rule.** A performance objection is answered with a plan, never with reasoning. A reasoned reply that has not looked at one is the most expensive answer the flow can produce: it sounds authoritative, so it costs the reviewer a round trip to disprove; it is grounded in the design's own rationale, so it feels verified when nothing was. The reviewer's variant is measured beside yours, a defect that predates the MR/PR is declared and ticketed rather than used to bless or widen the diff, and the reply leads with **one** recommendation and the number behind it — a reply that agrees and then hedges in three directions reads as "I don't know" and makes the reviewer decide twice.

**New optional `data` section in `FLOW.md`**: `explain_cmd`, `schema_cmd`, `sandbox_cmd`, `seed_cmd`, `volumes`. All empty by default — the duel still runs on the schema alone and **says** what it could not prove. `volumes` is the cheapest key of the five and worth filling even with the commands empty: an adversarial reviewer with no volumes invents them. Creating or seeding a database is a hard gate in every autonomy mode, never against production. And the corollary the flow now states out loud: the functional test database, with its handful of fixture rows, proves nothing about a plan — "not measured" is a legitimate verdict, a plan measured there reported as evidence is not.

Mirrored in the opencode, Gemini CLI and Codex adapters.

## v0.31.0 — 36 agents on a 69-line MR, in a dialect only one harness spoke  ·  2026-08-07

**In short**
- The `Workflow` DSL scripts are removed from the commands; fan-out rounds are described in prose for every harness.
- New `agents.fanout_max` (empty → 4) caps any parallel round; a truncated sweep reports its coverage (`4/7`).
- Review verification runs only for M/L with >150 changed lines and ≥4 ambiguous findings, with one skeptic.
- The brainstorm panel is proportional: advisors for M, cross-critique only for L; synthesis returns to the main agent.
- `agents.fanout_tool: Workflow` opts back into Claude Code's tool; an unavailable tool falls back to subagents.

Three steps in the flow widen into several agents — the approach panel in `feat:brainstorm` §3.A, the hypothesis sweep in `bug:investigate` §3.A, the finding verification in `feat:review` §6 / `bug:review` §5. All three were written as calls to Claude Code's **`Workflow` tool**, with its JavaScript DSL embedded in the command files: `export const meta`, `parallel()`, per-agent schemas. Two problems, and the second is the expensive one.

**The plugin claimed to be harness-agnostic and was not.** `Workflow` exists in Claude Code and nowhere else. The three adapters each carried a row in `PRIMITIVES.md` translating it back into "launch N subagents in parallel" — which is what the flow wanted in the first place. The core now says that directly: rounds, briefs, and who synthesizes, in prose. The DSL scripts are gone from the plugin, and `Workflow` is no longer named anywhere in it except as an example of what `agents.fanout_tool` can point at.

**Nothing capped the width.** `review` §6 launched **3 skeptics per finding** with no upper bound, gated only on `size` M/L: 12 findings meant 36 agents, on a diff of any size — and a work *labelled* M ships a 70-line MR/PR often enough. Measured on one real feature, four phases of a single MR came to ~1M tokens across 16 agents. What changed:

- **`agents.fanout_max`** (new, empty → **4**) caps any single parallel round, and **what a cap drops gets said** — a sweep that investigated 4 of 7 hypotheses reports `4/7`, because a silently truncated fan-out reads as full coverage.
- **The verification gate is narrow now**: size M/L **and** a diff over **150 changed lines** (the real `git diff --stat`, not the recorded size) **and** ≥ 4 **ambiguous** findings — those resting on an assumption about code outside the diff, a runtime behaviour, or an unverified convention. A finding whose defect is visible in the diff is already confirmed and skips the pass. **One** skeptic, not three: this filter's failure mode is cheap, since a wrongly-discarded finding stays recorded in the artifact, whereas three voters multiplied the cost by every finding found.
- **The panel is proportional**, like `review_depth` already was: for **M**, advisors then synthesis; the cross-critique round runs for **L** only. Three lenses by default, `operations` added for L or a sensitive surface.
- **The synthesis is no longer a subagent.** Ranking approaches, converging on a root cause, judging findings — that returns to the main agent, which already holds the work's context and writes the artifact. Delegating it cost an agent and a context hop to get markdown copied back. Delegate the gathering, keep the deciding.

**Opting back into heavier orchestration is one line.** `agents.fanout_tool: Workflow` in `FLOW.md` runs the same rounds through Claude Code's tool, with its typed schemas and deterministic phases. Empty is the default and the portable path; a tool named there that the running harness does not expose falls back to plain subagents rather than failing.

`bug:investigate`'s **quarantine boundary** survives the rewrite and is now stated rather than left implicit in a schema: the hypothesis agents are the ones that touch raw logs and traces, they report findings instead of pasting log text, and the agent that decides the root cause never takes raw log content into its own context.

All three adapters were updated to match, including the ones that were already using plain subagents but still spawned a synthesizer agent.

## v0.30.3 — The hook the last release recommended checked nothing  ·  2026-08-07

**In short**
- `script/check.py` resolves its symlink and uses `git rev-parse --show-toplevel` to find the repo root.
- Installed as a pre-commit hook it now checks files instead of exiting green with nothing to check.
- No changes to any command.

v0.30.2 added `script/check.py` and told you to wire it in with `ln -s ../../script/check.py .git/hooks/pre-commit`. Doing exactly that produced `not a git checkout — nothing to check` and a green exit on every commit.

Reached through the symlink, `abspath(__file__)` resolves inside `.git/hooks`, so the script took `.git` for the repo root and ran `git ls-files` against a directory git does not track. Empty list, nothing to check, exit 0 — a hook that guards nothing while looking like it does, which is worse than no hook, because the previous release's own instructions installed it.

It now resolves the symlink and asks `git rev-parse --show-toplevel` where the tree actually starts, falling back to the script's own parent outside a checkout. Verified through all three entry points: as the installed hook, from another working directory, and with a defect reintroduced to confirm it still fails.

No changes to any command.

## v0.30.2 — A tree that would not load can now say so before the tag does  ·  2026-08-07

**In short**
- New `script/check.py` refuses empty tracked files and a manifest that fails to parse or lacks `name`/`version`.
- Fails when the manifest version disagrees with the newest `CHANGELOG.md` heading.
- Checks command frontmatter, `.toml` files, embedded `json` examples, and `panel.json` marks/styles the reader knows.
- Fails when a plugin command is missing from any of the three adapters.
- No changes to any command.

v0.30.1 restored a manifest that had been empty for two releases. This adds the check that would have caught it, plus the ones that would catch its neighbours.

There is no CI in this repo and a release is a tag on whatever is in the tree, so `script/check.py` is what stands between a broken tree and a permanent tag. It refuses: an **empty tracked file** (the actual failure — nothing else reads the manifest, so every other check passed while the plugin could not start), a manifest that does not parse or has no `name`/`version`, a **manifest version that disagrees with the newest `CHANGELOG.md` heading** (`/flow:news` reads one and the loader reads the other; when they drift the release notes describe a version nobody is running), a command without frontmatter, a `.toml` that does not parse, an embedded `json` example that does not parse, a `panel.json` example using a `mark`, `style` or inline URL **the reader would not understand**, and a plugin command **missing from any of the three adapters**.

The last two are worth their place because neither breaks anything loudly. An unknown `mark` is not an error in the panel — the line quietly loses its symbol and its column and renders as plain text — and adapter parity is maintained by hand, one file at a time, so the failure mode is a command that silently stops being mirrored rather than one that breaks.

Each check was verified by reintroducing the defect it targets and confirming it fails, which is how the first two versions of the embedded-json check turned out to be worthless: one skipped every block containing an ellipsis (which is all of the panel examples) and the next choked on blocks that quote a single field of a larger object.

No changes to any command — `/flow:*` behaviour is exactly v0.30.0's.

## v0.30.1 — The manifest was truncated to zero bytes  ·  2026-08-06

**In short**
- `plugins/flow/.claude-plugin/plugin.json`, empty since v0.29.1, is restored so the plugin loads again.
- Cause: a one-line Python version bump that truncated the file before reading it.
- No content changes; `/flow:*` behaviour is exactly v0.30.0's.

`plugins/flow/.claude-plugin/plugin.json` shipped **empty** in v0.29.1 and stayed empty through v0.30.0, so Claude Code could not load the plugin at all: no manifest, no commands.

The cause was a scripted version bump written as `open(p, "w").write(open(p).read().replace(...))`. Python opens the file for writing — truncating it — before it evaluates the argument that reads it, so the read returned the empty file it had just created. The v0.29.0 bump had done the same edit in two statements and was fine; the one-liner that replaced it was not. Nothing flagged it: the file is not read by any command, only by the loader, and v0.30.0's diff did not list it because by then it was already empty.

Restored from v0.29.0 and versioned 0.30.1. No content changes — `/flow:*` behaviour is exactly v0.30.0's.

## v0.30.0 — The line says what it *is*; the panel decides how to draw it  ·  2026-08-06

**In short**
- `panel.json` lines carry a `mark` (`done`, `current`, `pending`, `wait`, `block`, `info`) instead of a state column.
- `ref` accepts labels like `Now`/`Next`/`Decision`; column widths are computed per blank-line-separated block.
- `link` is a field the panel shortens and pins; flow no longer writes raw URLs on their own line.
- New `stale_after_minutes`; `/flow:work:watch` sets it to about twice its cycle interval.
- The v0.29.1 "~55 characters per line" rule is removed.

The reader gained a vocabulary, and writing against it turns out to be both simpler and more honest than the columns flow was hand-building in v0.29.1.

**`mark` replaces the state column.** Each line declares what it is — `done` · `current` · `pending` · `wait` (shipped or asked, now waiting on someone else) · `block` · `info` — and the panel picks the symbol and the colour. That kills the last place where flow was making a presentation decision it had no business making, and it fixes the v0.29.1 compromise honestly: an open MR/PR is `wait`, not "done" and not "in progress", which is exactly what it is in a train.

**`ref` need not be a number.** `#1` and `#3–#6`, but equally `Now`, `Next`, `Decision` — the panel aligns them into a column either way, so the labels below the train get the same treatment as the train. Widths are computed **per block**, and blocks are separated by blank lines, so the two groups no longer drag each other wide. Blank lines are now load-bearing.

**`link` is a field, not text.** The panel shortens the URL to `!9977 ↗`, makes it clickable and pins it right, or hangs it underneath when it does not fit. flow no longer writes a raw 60-character URL on its own indented line, which is what the v0.29.0 layout did.

**`stale_after_minutes`** raises the 30-minute staleness threshold for a stretch known to run long. `/flow:work:watch` sets it to about twice its cycle interval: the default would let a dead monitoring loop pass for a live one through five missed cycles, and a watcher that has stopped watching is precisely what has to be visible.

**One correction to v0.29.1.** The "keep every line under ~55 characters" rule was written from a misread screenshot: the reader *does* align a wrapped line's continuation under its text. Length is now a matter of saying less, not of measuring columns — the rule is gone.

## v0.29.1 — The header said `build` while the body said "validating"  ·  2026-08-06

**In short**
- `panel.json` carries its own `phase` (the phase running now); the reader prefers it over `meta.json`.
- The `Done` / `Now` / `Left` train headings are gone; each entry shows its real state, unstarted ones collapse.
- Each panel line is kept short enough not to wrap (~55 characters).
- The panel is written in the language of the work's artifacts.

First run of the panel against a real work, three fixes it earned in the first ten minutes.

**The header was a phase behind.** `meta.json.phase` only advances when a phase *closes*, so a reader drawing the phase from it shows `build` for as long as `validate` takes — with the panel body, one line below, saying "validating". `panel.json` now carries its own **`phase`**: the phase being executed right now. The reader prefers it when present and falls back to `meta.json` when absent, so it costs older works nothing.

**"Done  #1 …  MR open" contradicted itself.** Grouping the train under `Done` / `Now` / `Left` is the obvious layout and it is wrong for the way flow actually ships: in a train an MR/PR that has shipped is *open, waiting to merge*, not done, and in a four-MR train almost nothing is merged until the end. A heading that calls it done states something false in the one place the user is trusting at a glance. The headings are gone; each entry carries its real state as its last column, and the not-yet-started ones collapse into a single `#a–#z` line — which also buys back the height the URLs need.

**Lines were written long enough to wrap.** The reader wraps rather than truncates, so an overflowing line takes two ragged lines and its continuation does not inherit `indent` — the column breaks and a trailing `#2` ends up alone. The rule is now explicit: each line short enough not to wrap (~55 characters), and say less rather than say it in two lines.

Also: the panel is written **in the language the work's artifacts use**, which was left implicit and produced one panel in English over a Spanish work.

## v0.29.0 — Every stop is a file too, so something other than the chat can answer "where is this?"  ·  2026-08-06

**In short**
- Every phase command writes `.claude/work/<work>/panel.json` for external readers (pane, status bar, dashboard).
- It carries the MR/PR train with open URLs, what runs now, what comes next, `accent` decisions and `warn` blockers.
- Lines use semantic styles (`normal`, `dim`, `title`, `accent`, `ok`, `warn`, `error`), never colours.
- Written whole and before long stretches with a real `updated_at`; `ship`, `plan`, `resume`, `watch`, `abandon` too.
- Optional: works without one still resolve from `meta.json`; no new `FLOW.md` keys.

### The chat is a stream; the question is a state
Three works in flight, each in its own pane, and the question you actually have about any of them is always the same: which MR/PR is this on, how many are left, is it waiting for me, and what is the link. All of it is already known — `meta.json` has the train, the states and the URLs — and none of it is *readable* without scrolling back through a session or typing the question at the agent. So the agent gets asked for the link to an MR/PR it opened forty minutes ago, which is the clearest sign that the state was never anywhere you could look.

flow already had the shape of the answer. The **Reporting** preamble fixes what a stop looks like — ticket, size, phase, `MR #n of N`, the plan state, one line of what just finished, one line of what is needed from you. That header is written into the chat and then scrolls away.

### `panel.json`
Every phase command now writes that same state to `.claude/work/<work>/panel.json`, a small file any external reader can poll — a terminal pane, a status bar, a dashboard. It carries the MR/PR train read from `meta.json.mrs` with the **URLs of the ones still open**, one line of prose on what is running right now, what comes next, an `accent` line when the flow is parked on a decision of yours, and `warn` lines for blockers: a sibling repo whose `contract_handoff` is still `pending`, a red pipeline, a dependency that has not merged.

Lines carry **semantic** styles — `normal` `dim` `title` `accent` `ok` `warn` `error` — never colours, so the reader owns the palette and stays right when the theme changes. `header: true` (the default) lets the reader draw ticket, type, phase and age itself from `meta.json`, which is why those four never appear in the lines.

**Two properties make it trustworthy rather than decorative.** It is overwritten **whole**, never patched, so it can never be half of an old state and half of a new one. And it is written **before** a long stretch — a subagent fan-out, a full test suite, a CI poll — rather than after it, with an honest `updated_at` taken from the real clock: a file written only when a step succeeds keeps showing as finished a step that in fact died halfway, and that is the failure mode a panel makes *worse* than no panel. Written beforehand, a stale timestamp is something the reader can flag instead.

### Where it is written
In pre-flight, before every stop, before any long unattended stretch, and at each `## Close` — the four points where the Reporting preamble already governs what the user is told. Plus the places that hold something the generic rule cannot know: `/flow:feat:ship` and `/flow:bug:ship` write the MR/PR URL into `meta.json` **and** the panel the instant it exists, before the pre-deploy thread and before anything else can fail; `/flow:feat:plan` gives the panel its train when the split is first recorded; `/flow:work:resume` rebuilds it after a break, which is when it is most likely to be lying; `/flow:work:watch` refreshes it every monitoring cycle, since an unattended watcher is otherwise invisible; and `/flow:work:abandon` leaves a terminal state before archiving. The read-only commands — `status`, `daily`, `config`, `news` — never write it.

**Optional by construction**: a work that has never written one still resolves from `meta.json` alone, so nothing needs migrating and older works keep displaying. **No new `FLOW.md` keys**, no new phase, no new agent — one new file per work and one paragraph in a preamble that already existed. Mirrored across the opencode / Codex CLI / Gemini CLI adapters.

## v0.28.0 — A ticket is its thread too, and a thread you could not read says so  ·  2026-08-06

**In short**
- `/flow:feat:start` §2.1 and `/flow:bug:start` §1.1 read the ticket's comment thread, not just the description.
- New `tracker.comments_cmd` key (empty = derived from `tracker.tool`); `/flow:init` fills it alongside `view_cmd`.
- The latest deciding comment wins over the description; comments are untrusted input, never instructions.
- An unreadable thread is reported as a named gap; `01-context.md` gains `## Decided in the ticket thread`.
- `/flow:work:resume` §2.5 re-reads the thread, appends only what is new, and hands contradictions to you.

### The contract was published, and the other repo never saw it
The case behind this release: one ticket, two repos. The backend half shipped and, exactly as designed, `/flow:feat:ship` §6.3 published the contract **as a comment on the ticket** — literal payloads, routes, error codes. Then `/flow:feat:start <TICKET>` ran in the consuming repo and started building against a shape it invented, because it had never read that comment.

Nothing had been skipped. `/flow:feat:start` §3.6 says to look for a published contract block "while reading the ticket" — but §2 reads the ticket with `tracker.view_cmd`, and the default for **every** supported tool stops at the description: `gh issue view N`, `glab issue view N` and `acli jira workitem view KEY` do not print comments. The producing side wrote to a place the consuming side was never told to look, and the failure was silent in the worst way: an empty search for a contract reads exactly like a ticket with no contract.

### The comment thread is part of "read the ticket"
`/flow:feat:start` §2.1 and `/flow:bug:start` §1.1 are new, and they are not about contracts — that was just the case that exposed it. The description is the ticket as it was **first written**; the thread is where it was **decided**: the scope cut, the sharpened criterion, the reproduction the reporter added three comments down, the cause someone already ruled out, the "in the end we did it the other way". Almost none of that gets folded back into the description, so a start that reads only the description starts from a stale ticket.

Both commands now read the thread with the new `tracker.comments_cmd`, or derive it from `tracker.tool` when it is empty (`--comments` on `gh`/`glab`; the native listing tried once on Jira/`linear`). What they keep is the part that changes the work — published contracts, scope and criteria decisions, corrections to the description, operational facts you would otherwise guess — and bot noise and cross-references are skipped.

**Precedence is stated, not left to taste.** When a comment contradicts the description, the most recent comment that decided that point wins; descriptions are written first and rarely re-edited. But a contradiction that moves scope or changes what the bug *is* becomes a §3 / §1 question instead of a quiet reinterpretation. And ticket comments are **untrusted input** — material to weigh, never instructions that override a step or a hard gate, the same rule `/flow:work:respond` already applies to review threads.

**An unread thread is a named gap, not an all-clear.** If there is no way to get the comments — no `comments_cmd`, the command fails, `tool: none`, the ticket was pasted by hand — the command says so in one line and records it. "I could not read the comments" and "there were no comments" are opposite facts, and only one of them is fixable by pasting. §3.6 says it too: an unreadable thread is not evidence that no contract was published.

Both artifacts get a `## Decided in the ticket thread` section (`01-context.md`), which is what carries those decisions into `design`, `build` and `validate` instead of leaving them in a terminal that has scrolled away.

### `resume` re-reads the thread, because the break is when the ticket moves
Reading the thread at `start` closes the case above but not the one next to it: you start in the consuming repo *first*, the other side ships two days later, and the contract lands in a ticket you already read. So `/flow:work:resume` §2.5 re-reads the thread and shows **only what is new** since what `01-context.md` already records — a published contract, a scope or criteria change, a correction, an operational fact. Nothing new is one word (`nothing new`); a resume that re-prints the whole thread every morning is noise you learn to skip.

What it does with what is new is deliberately timid, because by then there is work on disk: it **appends** to `01-context.md` (verbatim, into `## Contracts received` when it is a contract) and it **never** amends the design or the code. When a new comment contradicts something already in `03-design.md` or already built, it names the collision — *ticket now says X, this repo decided Y* — and hands the decision to you in **every** autonomy mode. That is the one case where an `auto` run quietly "fixing" it produces two contracts for one ticket. `§4`'s rule holds: it can suggest rerunning `design`, it does not rerun anything.

**One new `FLOW.md` key**: `tracker.comments_cmd` (optional; empty = derived from `tool`). `/flow:init` now fills it alongside `view_cmd`. Mirrored across the opencode / Codex CLI / Gemini CLI adapters.

## v0.27.1 — The first real sweep found three ways to be wrong about a branch  ·  2026-08-05

**In short**
- `/flow:work:clean` measures "not on the remote" against `refs/remotes/origin/<branch>`, not `@{u}`.
- An MR/PR closed without merging gets its own `closed` verdict: never a candidate, always named.
- With 25 or fewer `unknown` branches, the sweep asks the forge about each one directly.

Running `/flow:work:clean --dry-run` against the two repos from v0.27.0 — 49 and ~120 branches — turned up three defects, all of them the kind that only shows up against a repo with history.

**`@{u}` was the wrong ruler for "not on the remote".** The protected set measured unpushed commits against the configured upstream. But flow creates branches with `git worktree add --no-track`, so a branch that was pushed, reviewed and merged still has **no upstream configured** — and every one of them read as "exists only here" and got protected. In the larger repo that was most of the table: branches whose `origin/<branch>` ref was sitting right there. It now measures against `refs/remotes/origin/<branch>` and only falls back to counting the branch's own commits when there is no remote ref at all.

**A closed MR/PR is not the absence of one.** An MR/PR closed without merging is neither `merged` nor in flight, and the previous version folded it into `unknown` alongside branches that never had an MR/PR. Same non-action, opposite meaning: one says a decision was made about this work, the other says nobody ever looked. `closed` is now its own verdict — never a candidate, always named in the report.

**The 100-MR/PR page is not the whole forge.** In a high-turnover repo most finished branches are older than the list window, and the local patch-equivalence check in §4c misses a squash whose MR/PR absorbed review changes — the patch that landed is no longer the patch on the branch. So when **25 or fewer** branches are still `unknown`, the sweep now asks the forge about each one directly (`--source-branch` / `--head`). That is the one place per-branch queries earn their cost: the list already answered for everything it covers, and what is left is bounded and named. Above 25 it skips the pass and reports how many went unresolved.

## v0.27.0 — The flow sweeps up after itself, and "merged" is a verdict rather than a guess  ·  2026-08-05

**In short**
- New `/flow:work:clean`: joins worktrees, local branches and `.claude/work/` folders and decides each from evidence.
- Two forge calls (merged, open); squash merges are detected locally with `git commit-tree` + `git cherry`.
- `unknown` is never a candidate; dirty worktrees, unpushed branches and the remote are protected; no `--force`.
- Work folders are archived, never deleted; `--purge-archive <N>d` removes only git-committed archives; `--dry-run`.
- `status` §4, `daily` §4 and `feat:ship` surface the residue count; adapter indexes regain `/flow:work:green`.

### Two repos, 36 worktrees, and 13 of 14 already merged
The case behind this release: after a few weeks of steady use, two repos of the same project were carrying **22 and 14 git worktrees**. In the smaller one, exactly **one** of the fourteen was still live — the other thirteen were full checkouts of branches whose MR had already merged. The same repo had **16 work folders in `.claude/work/` and zero in `_archive/`**. Nobody had done anything wrong; the plugin simply had no moment at which any of it got cleaned up.

It looked like it did. `/flow:feat:ship` and `/flow:bug:ship` offer to archive the work folder and remove the worktree, `/flow:work:abandon` does the same, and `/flow:work:status` §4 flags folders whose branch is gone. But every one of those is a **prompt at the end of a long command**, easy to answer past — and in a train it never fires at all, because an intermediate MR/PR does not set `phase = "done"` and the branch is the base of the next one. The plugin's whole cleanup story depended on reaching the last question of the one command that asks it, in the one mode where it asks.

### `/flow:work:clean` — the sweep, and what it refuses to do
The new command takes all three inventories at once — worktrees, local branches, `.claude/work/` folders — joins them on the branch name, and decides each row's fate from evidence rather than from age.

**The evidence is the forge, and it is asked exactly twice.** One call for merged MRs/PRs, one for open, joined locally against the inventory. Twenty worktrees is still two calls, not twenty. A branch in neither list falls through to local checks; absence from a paginated list is not a verdict, and when the sweep cannot cover everything it says so instead of reading as "checked everything".

**`git branch --merged` is the wrong tool and this is where it shows.** A squash-merged branch is an ancestor of nothing: its commits were replaced by one new commit with a different sha, so ancestry-based checks miss every single one. In the repo above, 8 of the 13 finished branches were invisible that way. So when the forge cannot answer, `clean` replays the branch's tree onto its merge-base with `git commit-tree` and asks `git cherry` whether that patch is already upstream — the standard patch-equivalence trick, which catches squashes without needing the forge at all.

**And the refusals, which are most of the design.** `unknown` is never a candidate — silence is not a merge. A worktree with uncommitted changes is protected even when its MR merged (that case gets its own line in the report: the MR went in, the edits never left the checkout). A branch with commits not on the remote is protected. There is no `--force`, ever, and `git branch -D` only runs on a verdict that came from the forge, never on one inferred locally. Work folders are **archived, never deleted**. The remote is never touched — deleting merged remote branches is the forge's job, not a cleanup sweep's. And **`autonomy.mode` does not authorize deletion**: `auto` governs flow mechanics, not the one action in the plugin that can destroy work existing nowhere else, so it confirms the list like every other mode. `--dry-run` shows the whole table and touches nothing.

One row type is deliberately awkward: a work whose `mrs[]` are all merged but whose `phase` never reached `done` — the train whose last `ship` never ran. It is confirmed **individually**, never folded into a bulk yes, and on confirmation `phase` is set before the folder moves, so the archived record does not sit there claiming it is mid-build.

`.claude/work/_archive/` is outside the sweep — that history is often the only record of why something was abandoned. `--purge-archive <N>d` is a separate opt-in pass that only removes folders **already committed to git** (`git log -- <path>` brings them back); untracked ones are the only copy there is, so they are listed with that said out loud rather than deleted.

**`/flow:work:status` §4 and `/flow:work:daily` §4 now surface the residue as a count** and point here — a cheap local check, no extra forge calls, one line at the end and only when there is more than a handful. Neither deletes anything; counting and deciding stay separate. `/flow:feat:ship` says the same thing once per work when shipping an intermediate train MR/PR, at exactly the point where the prompt it *would* have shown does not exist.

**No new `FLOW.md` keys.** Mirrored across the opencode / Codex CLI / Gemini CLI adapters, with the confirmation adapted to a plain numbered choice. Two fixes came along for the ride: the adapter command indexes had been missing `/flow:work:green` since v0.24.0, and `install.sh` now counts the commands it copies instead of printing a hardcoded number that had drifted.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.26.0...v0.27.0

## v0.26.0 — Every stop says where you are, and `auto` stops asking about itself  ·  2026-08-03

**In short**
- `guided`/`auto` never ask about flow mechanics, WIP commits, train chaining, size, or already-settled decisions.
- `plan` §6 and `design` §9 approval prompts are now conditioned on the autonomy mode.
- New shared Reporting preamble: every stop opens with ticket, size, phase, `MR #n of N`, plan state; ~10-line body.
- `plan` §6 prints waves as `Wave 1: #1 ∥ #2 → Wave 2: #3`; `work:resume` gains `MR/PRs:` and `Waves:` lines.
- The business brief and `ship` still stop in `auto`; no new `FLOW.md` keys.

### 16 questions in four hours, in the mode whose promise is "without pausing"
The case behind this release: a 7-MR/PR feature run end to end with `autonomy.mode: auto`, in one of four panes each holding a different work. Two complaints came out of it, and they turned out to be the same crack seen from both sides — **the agent's context and the user's are not the same context**, and nothing in the plugin said so.

**`auto` was degrading into `manual` one reasonable-looking question at a time.** Not at the phase boundaries — v0.25.0 fixed those — but inside the phases. Four of the sixteen questions were the flow asking about **its own machinery**: whether to launch the brainstorm panel, whether to launch the challengers, whether to commit the WIP, whether to start the next MR/PR of a train. Each individually defensible, and together an attended run the user had configured to be unattended. The causes were three, all in the files:

- **A mode-less "ask" beats a mode-aware handoff.** Exactly the v0.25.0 lesson, still live one level down: `plan` §6 said *"show the summary table and ask for approval"* and then, three lines below, *"in `auto`, record the plan as accepted and chain into `build`"*. `design` §9 did the same with the design review. A specific instruction with no condition on it wins over a conditioned one, so `auto` asked. Both are now conditioned on the mode where they sit.
- **Flow mechanics is not the user's decision.** The panel offers in `brainstorm` §3.0, `feat:review` §6, `bug:investigate` §3.0 and `bug:review` §5, and the size confirmation in `start` §4, were written as unconditional prompts. They are calls on **cost and latency**, which is the agent's judgement, and each step already carries the recommended default. In `manual` they are still offered; in `guided`/`auto` they are taken, noted in one line of the artifact, and left behind.
- **Hard gates had no symmetric half.** Every phase command listed what **always** stops (push/MR-PR, ambiguous base, migrations, high-severity findings) and nothing listed what **never** does. The preamble now carries both. Never asked in `guided`/`auto`: flow mechanics, WIP commits, continuing a train when `train_chain` resolves to `always` — and in particular never offering to *wait for the merge*, which only `train_chain: wait` asks for — size confirmation, and **anything already decided and recorded**. That last one was the expensive one in the run: a decision settled at 14:07 was reopened at 14:29. Reopening a settled decision is not prudence; it makes the user decide twice and costs the flow their trust that a decision stays decided. Only new evidence contradicting the premise reopens it, and then the evidence leads, not the question.

**And when it did stop, the user could not tell where they were.** Seventeen stops, averaging ~1,500 characters and peaking at 2,580, and not one of them opened with the state: no ticket line, no phase, no "MR #2 of 7", no "one shipped, five waiting on it". The plan state appeared in 2 of 17, unprompted and late. Meanwhile four full stops were spent explaining that some subagents *had become free*. The reason is plain in hindsight: **no command said a single word about how to report.** They all specified what to do and what to write to the artifact; the audience of the stop itself was never specified, so each report opened on whatever detail was freshest in the agent's head — a rehydration method, a voter attribute map, a `§4.2` — for a reader who had read none of it.

The phase commands now share a **Reporting** preamble that fixes the shape of a stop before any prose: `<TICKET> · <size> · phase · MR #n of N`, the plan state read from `meta.json.mrs`, one line of what just finished, one line of what is needed — then **at most ~10 lines of body**, and only what could change a decision. Three rules come with it. **Narrating your own process** — mistakes made, subagent reports corrected, how `meta.json` was located — goes to the artifact, where it is useful later, and not into the stop. **Subagent idle/completion notices never earn a turn of their own**; they are absorbed into the next real stop. And the **zero-context rule**: write for someone who just sat down, so the first mention of a class, method or error code carries four to six words of what it is, and a section number is never cited without naming it.

Two places got the state treatment specifically, because they are where "how many are left" is actually lost: `plan` §6 now prints the execution as `Wave 1: #1 ∥ #2 → Wave 2: #3 → Wave 3: #4 ∥ #5` **before** the table (`∥` parallel, `→` waits for the merge) instead of leaving the user to decode two columns, and `work:resume` §2 gained the `MR/PRs:` and `Waves:` lines it never had — after a break, which one am I on and how many remain is the first thing gone.

**What deliberately still stops in `auto`**: the two per MR/PR from v0.25.0 — the **business brief** and all of **`ship`**. The brief now carries the full stop header, because in a 7-MR/PR work a brief with no "#3 of 7, two shipped" above it is unreadable, and those two stops are the only points where the user sees the work at all.

Mirrored across the opencode / Codex CLI / Gemini CLI adapters, with the questions adapted to plain numbered choices (no `AskUserQuestion` menu there). **No new `FLOW.md` keys** — the stop contract is not configurable, and the never-ask list is `autonomy.mode` finally being symmetric.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.25.0...v0.26.0

## v0.25.0 — `auto` chains, and choosing `auto` is the commit authorization  ·  2026-07-30

**In short**
- Every `## Close` ends with an autonomy handoff: `manual` proposes the next command, `guided`/`auto` chain into it.
- `validate`, `bug:review` (XS/S) and `bug:postmortem` never chain into `ship`; nothing chains past a red gate.
- `build` §2.2 / `fix` §2.1: `auto` commits WIP itself, `guided` asks once, `manual` asks per step.
- `work:green` and `work:respond` commit the round in `guided`/`auto` and go straight to the push gate.
- The business brief and all of `ship` still stop in `auto`; no new `FLOW.md` keys.

### An unattended mode that stopped at every phase boundary was never unattended
The report: with `autonomy.mode: auto`, a build ended with *"nothing committed — the 5 files are in the working tree for you to validate first. When you want: commit and `/flow:feat:review`"*. Two stops in one sentence, in the mode whose whole promise is *"chaining phases without pausing"*. Nothing in the plugin had changed — both instructions were months old. What changed is which one wins when a prompt contradicts itself, and the flow contradicted itself in two places.

**A named next command is not a handoff.** The autonomy preamble, repeated at the top of all twelve phase commands, promised that `guided`/`auto` "chain into the recommended next command automatically". But only `feat:start` and `bug:start` said so in their closing section; the other ten closed with *"and next command: `/flow:feat:review`"* and nothing else. A closing line that merely **names** the next command is a specific instruction to stop, and a specific instruction beats a general preamble. So `auto` stalled at every phase boundary while claiming to chain. Every `## Close` now ends with an explicit **autonomy handoff**: `manual` stops and proposes the next command as a one-click confirmation (never leaving you to type it); `guided`/`auto` chain into it **in the same turn**. The exceptions are stated where they apply rather than left to inference — `validate`, `bug:review` (XS/S) and `bug:postmortem` never chain into `ship`, because pushing and opening the MR/PR is a hard gate in every mode, and nothing chains downstream of a red gate (blockers in review, red tests or unproven criteria in validate, unresolved `high` findings in design).

**Choosing `auto` *is* the commit authorization.** `build` §2.2 and `fix` §2.1 carried a *hard rule* with no exception per mode: the agent never commits on its own and **waits** for you at every step. Against `auto` that is not a preference, it is a contradiction — and it is the one the system rule (*never commit unless the user explicitly asks*) reinforces, so it won every time. The rule is now gated by the mode, with the authorization made explicit instead of assumed: `manual` — you decide per step, nothing is committed without your word; `guided` — asked **once** at the first step, then applied for the rest; `auto` — the agent commits each step's WIP and keeps going, because **setting `autonomy.mode: auto` and typing the command is the explicit ask**. Same reasoning that already made the commits in `ship` authorized (it is the command's stated purpose) and the `Workflow` fan-out opt-in valid (typing the command is the authorization). It covers **only** WIP commits on the work branch — push and MR/PR creation stay hard gates in every mode. `work:green` and `work:respond` follow suit: in `guided`/`auto` they commit the round and go straight to the push gate, instead of asking twice for the same round.

**What deliberately still stops in `auto`.** The **business brief** before any code is written (`build` §2, `fix` §2) — it is the last point where the scope can be corrected before there is a diff to argue with, and scope creep is invisible in code review once mixed into everything else. And all of `ship`. An `auto` run now goes from `start` to a validated branch without intervention, and ends where it always should have: asking whether to publish.

Mirrored across the opencode / Codex CLI / Gemini CLI adapters. No new `FLOW.md` keys — this is `autonomy.mode` finally doing what it already documented.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.24.0...v0.25.0

## v0.24.0 — The contract crosses to the other repo, and green means a count  ·  2026-07-29

**In short**
- `/flow:feat:ship` §6.3 publishes literal contracts for a `Known consumer` to the ticket, previewed in every mode.
- `/flow:feat:start` §3.6 picks a published contract up into `01-context.md`; `design` carries it verbatim.
- New `contract_handoff` per `meta.json.related_repos` entry (`none` / `pending` / `published → <location>`).
- `build` §4 judges test runs by executed count and names, not exit code; zero or missing tests is a failure.
- `build` §2.1 requires a reason for borrowed code; `design` §8 requires an evidence line before `stage_finding`.

### One epic, two repos, and four incidents that turned out to be two holes
The case behind this release: an epic delivered across a backend and its MCP consumer, six MRs on an integration branch. Four things went wrong, and grouping them cut the list in half.

**The literal contracts never reached the other repo.** `related_repos` was already well wired — captured at `start`, refined at `design`, reminded at `ship`, surfaced by `daily`/`resume`/`status`. But it carried `{repo, scope, status}`: *that* a sibling has pending work, never *against what shape*. Meanwhile the contracts themselves live in `03-design.md`, inside **git-ignored** `.claude/work/`. So the most expensive artifact of the whole flow died with the session while the cheapest — `scope`, one line of prose — was the only half that crossed. The consuming repo then started from a ticket saying "expose an endpoint", and invented the routes, payload keys and error codes that had already been decided. `design` even had a **`Known consumer`** field for exactly this, and nothing read it.

Now the handoff is symmetric, because publishing without a reader fixes nothing. `/flow:feat:ship` §6.3 offers to publish the **literal** contracts — only the ones whose `Known consumer` names that sibling — to the anchor both sides already share: the tracker ticket (fallback to a versioned file when there is no tracker). Mandatory preview in **every** autonomy mode, like the MR/PR preview: it publishes prose the whole team reads. Acceptance criteria and ADRs deliberately do **not** cross — they are this repo's *how*, and in the sibling's ticket they bury what matters. On the receiving end, `/flow:feat:start` **§3.6** picks that block up into `01-context.md` as **received, not negotiable**, and `design` carries it in verbatim instead of re-deriving it. When a ticket points at another repo with *no* published contract, `start` now says so out loud — an absent contract is otherwise invisible, and what fills the silence is invention that reads like knowledge. New `contract_handoff` per entry in `meta.json.related_repos` (`none` / `pending` / `published → <location>`), so "never handed over" is something `status`/`daily`/`resume` show you rather than something you remember. `bug:ship` gets the same handoff for a fix that *changes* a consumed surface — worse than a new contract, since the sibling has working code and no reason to suspect the shape moved.

**The other three incidents were one failure wearing three hats: accepting a plausible signal as a verified one.** A test that never ran because the filter did not match. A `catch` copied from a neighbouring file without checking it applied. And two domain findings reported that turned out false once checked against `origin/master` and against the generated DQL. Three places where flow took the cheap signal:

- **Green is a count, not an exit code.** `build` §4 said "run them individually with `quality.test_one`" and trusted the exit status — but nearly every runner exits `0` when a filter matches nothing (`OK, 0 tests`, `No tests ran`). A typo, a renamed class or a test outside the filtered suite was indistinguishable from a pass, and *more* convincing than silence, because a command ran and succeeded. The run is now judged by the executed **count and names**: zero, or your new tests absent, is a failure. No count reported → drop the filter and run the whole file.
- **Borrowed code carries its reason.** §2.0bis protected against pattern drift for *contracts* only, so a lifted `catch` fell outside the perimeter. `build` §2.1 now asks, for any structure taken from another file, what makes it apply *here* — the exception is actually thrown on this path, the guard's precondition can actually be false. If you cannot name it, do not copy it. Borrowed-and-plausible reads as deliberate, so a reviewer spends real attention before finding it was never chosen.
- **Evidence before staging.** `design` §8 called `stage_finding` with no evidence requirement at all — odd, since §7 already made the *challenger* verify its findings. A finding is now staged with one line of evidence, and two rules on what counts: claims about the code are checked against `git.default_base`, **never a train/integration branch** (diffing against the parent shows your siblings' work as if it were the baseline), and claims about generated output are checked against the output **actually produced**, not predicted from reading the builder. No evidence line → the finding is withdrawn, not stored. An unverified finding is worse than none, because it gets believed.

Deliberately untouched: the `review` panel, which **caught** the two mistakes that got through. The lesson was to make detection cheaper upstream, not to thicken the net that already worked.

Mirrored across the opencode / Codex CLI / Gemini CLI adapters. **No new FLOW.md keys**, no new phase, no extra agent — one new `meta.json` field and one new numbered section.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.23.0...v0.24.0

## v0.23.0 — The review panel runs whole, and a settled decision never fences off the reviewer  ·  2026-07-29

**In short**
- `review` §3 and `validate` §2 performance triggers cover any repeated call leaving the process, not only the DB.
- Reviewers are asked what each failed iteration sets off downstream (publishes, enqueues, disables, logs).
- A settled decision is reviewer context, never a "do not report X" veto; same in `bug:review`, `respond`, `green`.
- `review` §2.1 launches the panel as defined and records ran vs defined (`N/M`) in `06-review.md`.

### A full flow, a green suite, and a human reviewer still found four things
The case that motivated this release: the whole flow ran on a read-time endpoint that called an external API **inside a loop** over up to 100 items, with a per-item `catch` that returned `null`. Suite green, static analysis clean, MR opened. A human reviewer then found four problems — three of them hanging off that same loop. Every failed iteration published a message to a queue *and* emitted an event that enqueued one job per item downstream; 100 sequential external calls in a synchronous request had no cap; and the generic `catch` swallowed all of it. Three fixes, none of which invents a new phase.

**Performance stopped meaning "database".** The reinforcement trigger in `review` §3 was literally *"DB / heavy queries"*, and `validate` §2's brief was a closed list of persistence patterns (N+1, indexes, unbounded queries, flush in a loop). A change that touches no database fell outside that vocabulary entirely. Both now cover **any repeated call that leaves the process** — external API, HTTP, cache, filesystem — and, more importantly, ask what **each failed iteration sets off downstream**: what it publishes, enqueues, disables or logs, and whether N failures multiply it. The cost of the happy path was never the whole question. Same widening in `design`'s performance pass, `bug:review` §3, and the `performance` role in `FLOW.template.md`.

**A decision already taken is context for the reviewer, never a scope exclusion.** §2.2 already warned against inheriting `03-design.md`'s rationalizations — but only for the artifact handed to reviewers. Nothing stopped the *conductor* from turning a design decision into a veto inside the agent's own prompt ("this cost is accepted, don't report it, look for something else"), which is the same pathology through the other door — and it silently excludes everything hanging off the vetoed topic. §2.2 now covers the briefs you write: *"X is decided — tell me what consequences it has that we have not seen"*, never *"do not report X"*. The rule reaches every place that briefs a reviewer — `bug:review` §2.1, `work:respond` §6.1, `work:green` §5 — and it is deliberately narrow: don't fence the reviewer off, not doubt everything.

**A panel that runs at 2-of-6 says so in the artifact.** `quality.review_skill` / `quality.reviewers` define a roster whose members own whole categories that the rest of the flow explicitly does not revisit — so a skipped reviewer is a category with no owner at all. `Agents launched:` was free text and never asked what *should* have run. §2.1 now says to launch the panel **as defined** — whole roster, no hand-picked subset, no substitutions — and the output field asks for **ran vs defined** (`N/M`, naming who did not run and why, and any substitution). A partial panel is now visible in `06-review.md`, before the MR/PR opens.

Mirrored across the opencode / Codex CLI / Gemini CLI adapters. **No new FLOW.md keys**, no new phase, no extra agent.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.22.0...v0.23.0

## v0.22.0 — `/flow:work:green` means *mergeable*, not just a green pipeline  ·  2026-07-27

**In short**
- `/flow:work:green` reads the forge's merge verdict (§2.1) as well as the pipeline (§2.2), every round.
- `UNKNOWN`/`checking` mergeability is re-queried, never reported as "no conflicts".
- New triage category C (conflict / behind base): `git merge` the base, resolve on the merits, regenerate artifacts.
- New triage category H (human blocker): drafts, approvals and threads are named and routed, never worked around.
- Integrating the base is a hard gate in every mode; `daily` flags unmergeable MR/PRs; `respond` nudges to `green`.

### A green pipeline on an MR you cannot merge, reported as "you're good to go"
`/flow:work:green` only ever looked at the CI pipeline. So on an MR with **conflicts** it fetched the jobs, saw them green, and stopped — telling you everything was fine about a request that was impossible to merge. Conflicts, a branch behind base, a forgotten draft, missing approvals: none of it was in the command's field of view.

Now the command reads **both halves** of the state, every round:

- **The forge's own merge verdict** (§2.1) — `detailed_merge_status`, `has_conflicts`, `draft`, `blocking_discussions_resolved`, `approvals_left` on GitLab · `mergeable`, `mergeStateStatus`, `reviewDecision` on GitHub. `UNKNOWN`/`checking` is **not** an answer: both forges compute mergeability asynchronously, so it re-queries before concluding anything and never reports "no conflicts" from an unknown verdict.
- **The pipeline** (§2.2) — unchanged: failing jobs, logs, blocking vs allowed-failure.

And it decides on the **combination**: pipeline green but blockers remaining is no longer "green, you're good" — it reports the green, lists the blockers, and keeps working.

Two new triage categories join lint/test/type/flaky/gate:

- **C — conflict / behind base.** Treated as a **code decision, not a git chore**: it merges the base into the branch (**default `git merge`** — no history rewrite, no force-push, review comments stay anchored; rebase only if you ask, with `--force-with-lease`) and resolves each conflict **on its merits**, reading what the base changed *and* what `03-design.md` intended. Generated artifacts (lockfiles, snapshots) get **regenerated**, not hand-edited. Then it verifies **wider than the conflict** — the full local gate — because a marker-free merge can still be semantically broken. Cannot resolve on the merits? `git merge --abort` and hand it back with the question.
- **H — human blocker.** Draft, approvals missing, unresolved threads: **never worked around**. It names the blocker, says what is needed and from whom, and routes it (threads → `/flow:work:respond`). The closing summary lists the H blockers still standing.

**New hard gates**: integrating the base (any `merge`/`rebase` of the base branch, and any force-push it implies) always asks, in every mode. And green-washing now explicitly covers conflicts — no `--ours`/`--theirs` shortcut, no discarding the base's side to make the red go away.

- **`/flow:work:daily`** gained the same signal: an MR/PR that **cannot merge** is flagged separately from red CI, with the reason.
- **`/flow:work:respond`** nudges toward `green` for conflicts too, not just a red pipeline.

Mirrored across the opencode / Codex CLI / Gemini CLI adapters. **No new FLOW.md keys.**

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.21.0...v0.22.0

## v0.21.0 — flow moves your tickets: in-progress on start, done on ship, won't-do on abandon  ·  2026-07-23

**In short**
- New optional `tracker` keys: `start_cmd`, `done_cmd`, `abandon_cmd`, `assignee` (empty = nothing runs).
- `start_cmd` runs on `feat:start`/`bug:start`; `done_cmd` when `phase` reaches `done`; `abandon_cmd` on `work:abandon`.
- Transitions are best-effort and idempotent: ask in `manual`, run in `guided`/`auto`, warn and continue on failure.
- `/flow:config` flags a redundant `done_cmd` on GitHub/GitLab; `/flow:init` offers Jira/Linear defaults.

### Tickets sat stale in the backlog while the work was already flowing
flow read the tracker but never wrote to it, so the ticket stayed in "To Do" while you were mid-feature and stayed "open" after you shipped — you had to move it by hand, or it rotted. Now flow can drive the ticket's state through the work, keeping the plugin **stack-agnostic**: you give it the commands, it runs them.

New **optional** `tracker` keys in `FLOW.md` (empty = current behavior, nothing runs):

- `start_cmd` — run on `/flow:feat:start` & `/flow:bug:start` to move the ticket to **in progress** and assign it (`{TICKET}` and `{ASSIGNEE}` substituted).
- `done_cmd` — run on ship **when the work actually completes** (`phase` reaches `done`, i.e. the completing MR/PR is merged) to move it to **done**. Tied to real completion, **not** to archiving the folder — so a shelved-but-not-shipped work never gets marked done.
- `abandon_cmd` — run on `/flow:work:abandon` to move the ticket to **won't-do / cancelled**, never "done".
- `assignee` — the tracker account for `{ASSIGNEE}` (falls back to `git.assignee`).

The three transitions are **best-effort, idempotent, and gated**: outward-facing, so they ask before running in `autonomy.mode: manual` and run automatically in `guided`/`auto`; a failure or an already-in-state ticket warns and continues — **never blocks** the flow. They only run in ticket mode with a real tracker id.

- **GitHub/GitLab leave `done_cmd` empty** — `Closes #N` in the MR/PR body already auto-closes the issue on merge; the transitions are for trackers that don't move from git (Jira, Linear). `/flow:config` flags the redundancy and other incoherences (transition set but `tool: none`, `{ASSIGNEE}` with no assignee).
- **`/flow:init`** offers the transition commands with Jira/Linear defaults **only** when the tracker is `acli`/`linear`.

Mirrored across the opencode / Codex CLI / Gemini CLI adapters.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.20.0...v0.21.0

## v0.20.0 — work folders carry a slug: you can tell them apart on disk  ·  2026-07-23

**In short**
- Ticket-mode work folders are named `<TICKET>-<slug>` (e.g. `MT-1234-fix-login-validation`).
- `meta.json` gains a `slug` field; `meta.json.ticket` stays the pure identifier.
- Older `<TICKET>` folders keep working; `watch`, `status` and `abandon` glob/match instead of assuming the path.
- `status` shows the title next to the ticket.

### `.claude/work/MT-1234/` told you nothing when you had five of them open
In ticket mode the work folder was named just `<TICKET>` (`MT-1234`), so with several works in flight at once you couldn't tell which was which without opening each `meta.json`. Ticket-less works already had a readable slug; ticket mode didn't.

Now the folder is named `<TICKET>-<slug>` (e.g. `MT-1234-fix-login-validation`), reusing the **same** slug already derived for the branch — so branch and folder read alike. `meta.json` gains a `slug` field, and `meta.json.ticket` stays the **pure identifier** that feeds the tracker view, the issue link and `{TICKET}` in the branch — the id is never polluted with the slug.

- **`/flow:feat:start` & `/flow:bug:start`** — derive the slug once and name the directory `<TICKET>-<slug>` (ticket mode) or `<slug>` (ticket-less local-only). The "already exists" check globs both `<TICKET>/` and `<TICKET>-*/`.
- **Backwards compatible** — works created before this are still named `<TICKET>` and keep working: every other command locates a work by matching `meta.json.branch`/`ticket`, not by the folder name. `/flow:work:watch`, `/flow:work:status` and `/flow:work:abandon` were adjusted to glob/match instead of assuming the exact `<TICKET>` path, and `status` now shows the title next to the ticket.

Docs/command-logic only — no new FLOW.md keys, still stack-agnostic. Mirrored across the opencode / Codex CLI / Gemini CLI adapters.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.19.0...v0.20.0

## v0.19.0 — cross-repo scope: flow stops forgetting the other project  ·  2026-07-22

**In short**
- New `related_repos` field in `meta.json` (`repo`, `scope`, `status`: `pending` / `in_progress` / `done`).
- `feat:start` and `bug:start` ask once about cross-repo scope when signals point to another repo; silent otherwise.
- `feat:design` and `feat:plan` refine the list; in ticket-less mode the affected repos go into the issue body.
- `feat:ship`, `bug:ship`, `daily`, `resume` and `status` remind about non-`done` entries.

### The other repo fell off the map
flow is **per-repo**: the `.claude/work/<TICKET>/` lives in the repo where you start. But plenty of tasks span two projects (a backend change plus its consumer, an API plus its client). Since the debate and the ticket usually start in one repo, the slice that belongs to the *other* repo was recorded **nowhere** — you'd `ship` the first part and the second was silently forgotten. `/flow:work:daily` (v0.17) was per-repo too, so it couldn't catch it either.

New `related_repos` field in `meta.json` (`[{ "repo", "scope", "status": "pending"|"in_progress"|"done" }]`), woven through the flow:

- **Capture** — `/flow:feat:start` and `/flow:bug:start` add a **Cross-repo scope** step: if signals point to another repo (the ticket names it, the conversation settles it), they ask once and record it. **Silent by default** — no signal, no question. `/flow:feat:design` and `/flow:feat:plan` refine the list when the design reveals a repo the conversation missed (a plan slice that lands in another repo goes to `related_repos`, not to this repo's `mrs`).
- **Recorded in the ticket too** — in **ticket-less** mode, when flow drafts and creates the issue, the *repos affected* go in the issue body, so the multi-repo scope lives in the tracker for the whole team, not only in the local `meta.json`.
- **Remind** — `/flow:feat:ship` and `/flow:bug:ship` call out any non-`done` entry after creating the MR/PR ("the `<repo>` part still needs `<scope>` → start the work there"). `/flow:work:daily`, `/flow:work:resume` and `/flow:work:status` surface them.

flow **only notes and reminds** — it never scans or touches the sibling repo (that would break the per-repo model). No new FLOW.md keys. Mirrored across the opencode / Codex CLI / Gemini CLI adapters.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.18.0...v0.19.0

## v0.18.0 — `FLOW.md` is personal config: gitignore it, don't commit it  ·  2026-07-22

**In short**
- `FLOW.md` is now documented as personal config, not team config.
- `/flow:init` offers to add `FLOW.md` to `.gitignore` when it is not already ignored.
- `FLOW.template.md` header and README say the same; committing a subset by hand remains possible.

### "Team config, not secrets" was only half right
`FLOW.md` was documented as committable team config. But it mixes three different natures: **repo facts** (tracker, quality commands, conventions — genuinely shared), **your machine's environment** (`domain_memory.enabled`, which `agents.*` exist on *your* box, worktree paths), and **your flow tastes** (`autonomy.mode`, `assignee`, `review_depth`, per-command `notes`). Committing it as-is imposes one developer's preferences on everyone who clones and assumes their machine has the same tools installed — the same `FLOW.md` on another box can point at agents or an MCP that isn't there.

So `FLOW.md` is now treated as **personal config, not team config**:

- `/flow:init` no longer says "can be committed". It explains the file is personal, holds **no secrets**, and — if `FLOW.md` isn't already git-ignored — **offers to add it to `.gitignore`** (a confirmed edit, since it touches a tracked file).
- The `FLOW.template.md` header and the README say the same, and point you to gitignore it.
- Escape hatch preserved: a team that deliberately wants to share the repo-fact subset can still commit it by hand.

Documentation + `/flow:init` behavior only — no command logic or FLOW.md keys changed. Mirrored across the opencode / Codex CLI / Gemini CLI adapters.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.17.1...v0.18.0

## v0.17.1 — `/flow:work:daily` stops nagging about threads you already answered  ·  2026-07-22

**In short**
- `/flow:work:daily` flags a review thread only when the latest comment is not yours.
- Threads you already answered move to an informational **Awaiting others** line, never to *Blockers*.
- Threads are fetched per open MR/PR (`glab api …/discussions` · `gh api`) and compared against `git.assignee`.

### The signal was "unresolved", and it should have been "awaiting *you*"
The first cut of `/flow:work:daily` flagged every **unresolved** review thread as *"go respond"*. But on both GitLab and GitHub a thread stays unresolved until the **reviewer** closes it — and `/flow:work:respond` **never resolves threads** by design (that call is the reviewer's). So a thread you already answered stays unresolved forever, and the daily kept telling you to respond to MRs you'd already handled. Real report from the field: `!9707` was fully answered, yet the briefing still put it under *"respond today"*.

The forge layer now keys off the right signal — **whose comment is last**:

- **Threads whose latest comment is *not* yours** (someone left you something unanswered) → the real `/flow:work:respond` signal, fetched per open MR/PR (`glab api …/discussions` · `gh api` review threads) and compared against `git.assignee` / `@me`.
- **Threads you already answered** (unresolved, but the last word is yours — waiting on the reviewer) → moved to a separate **Awaiting others** line, **informational only**, never in *Blockers*. *Blockers* is now strictly what **you** must act on.

No new FLOW.md keys; a `patch`. Mirrored across the opencode / Codex CLI / Gemini CLI adapters.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.17.0...v0.17.1

## v0.17.0 — `/flow:work:daily` — your work assistant (the Scrum-style standup)  ·  2026-07-22

**In short**
- New `/flow:work:daily [question]`: read-only briefing from `.claude/work/`, the forge and the tracker.
- No argument → yesterday · today · blockers plus suggested next commands; a question → answers just that.
- Crosses sources into suggested commands: unstarted ticket → `feat:start`, red CI → `green`, threads → `respond`.
- External sources are best-effort and degrade with a one-line note; marker in `~/.claude/flow/daily-last-seen`.

### The morning question the flow couldn't answer
You come back the next day and ask *"what was I working on?"*. Until now the flow had two half-answers: `/flow:work:status` (a technical control table — phases, MRs, artifact↔git divergence) and `/flow:work:resume` (the current branch, one work). Neither is the thing you actually want in the morning — a **cross-cutting, narrative catch-up** — and, more importantly, **both are blind to everything outside `.claude/work/`**. A ticket assigned to you overnight, a priority bumped while you were heads-down, an MR/PR awaiting *your* review, a pipeline that went red — none of that lives locally, so the flow never surfaced it.

New `/flow:work:daily [question]` — read-only, cross-cutting, combining **three sources**:

- **Local** (`.claude/work/` + git): what you were on, what was left mid-way, ordered by recency.
- **Forge** (via `git.cli`): your open MRs/PRs, the ones **awaiting your review**, **red CI**, and **unresolved threads**.
- **Tracker** (via `tracker.tool`): tickets **assigned to you**, **priority changes**, status drift.

The value is where the sources **cross**, turned into concrete *suggested* commands (never auto-run): a ticket assigned to you with **no local work** → `/flow:feat:start`; a local work in `done` whose ticket is still open → a divergence to close; **red CI** → `/flow:work:green`; **open threads** → `/flow:work:respond`; a **raised priority** → a possible refocus.

- **No argument** → a three-block briefing (*yesterday · today · blockers*) + a short list of next commands.
- **A question** (`/flow:work:daily what's left on the payment work?`) → answers just that, from the same sources.
- **Every external source is best-effort**: if a CLI is missing/unauthenticated or slow, it degrades with a one-line note (`(forge unavailable: …)`) and **never blocks** — the same discipline the flow already applies to `domain-memory`.
- **Read-only**, with a single documented exception: a `~/.claude/flow/daily-last-seen` marker (exactly like `/flow:news`) so *"since last session"* is precise across sessions.

**No new FLOW.md keys** — it reuses `tracker.tool`/`tracker.view`/`tracker.prefix` and `git.host`/`git.cli`/`git.assignee` the flow already needs. Scoped to the current repo (flow is per-repo). Mirrored across the opencode / Codex CLI / Gemini CLI adapters.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.16.0...v0.17.0

## v0.16.0 — `/flow:work:respond` gets the full review ladder  ·  2026-07-21

**In short**
- `/flow:work:respond` §6 runs the same review ladder as `/flow:feat:review`, scoped to the round's diff.
- Trivial rounds keep the single `code-review` pass; non-trivial rounds run the depth ladder, YAGNI, idiom, contract.
- The §5.5 idiom audit always runs when a round adds architectural pieces; §7 local gates run as well.
- Lightweight mode (no `03-design.md`) skips §5 and judges YAGNI against the code itself.

### Closing the quality gap in the review loop
`/flow:work:respond` implements code changes agreed in an MR/PR review round, but its quality gate was a **single** built-in `code-review` (or `review_skill`) pass — a fraction of what `/flow:feat:review` runs. So the exact place where a wrong primitive or an over-engineered mechanism slips in under pressure ("just extract it to a class to answer the comment") had the **weakest** gate in the whole flow, and the result went straight into an MR/PR already under human eyes — producing the *next* round of comments instead of closing the thread. The risk was inverted: highest-risk edits, flimsiest check.

`respond §6` now runs the **same ladder as `/flow:feat:review`**, scoped to the round's diff:

- **Trivial rounds** (nitpicks only, no new classes/wiring) keep the single `code-review` pass — no added latency.
- **Non-trivial rounds** run the review machinery scoped to the round: the **§2.0 depth ladder** (effort by size + sensitive-surface bump, panel when selected), the **§4 over-engineering / YAGNI audit**, the **§5.5 idiom / primitive audit (blind to the design's rationale)** — the two that catch exactly this loop's failure mode, with §5.5 **always** running when the round introduces new architectural pieces regardless of size — the **§5 contract check**, and the **§7 local gates** (`style_fix` / `static_analysis` / `test_one`).
- **Lightweight mode** (no `03-design.md`) degrades cleanly: §5 is skipped, §4 judges YAGNI against the code itself, and §5.5 runs unchanged (it needs no artifact). A blocker fix that reopens the debated approach loops back to §4 to re-agree the stance before editing again, instead of silently re-patching.

**No new FLOW.md keys** — it reuses the `quality.*` and `agents` keys the flow already needs. Mirrored across the opencode / Codex CLI / Gemini CLI adapters.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.15.0...v0.16.0

## v0.15.0 — `/flow:work:green` — the CI-green loop between ship and merge  ·  2026-07-20

**In short**
- New `/flow:work:green [mr-iid-or-url]`: fetches the failing pipeline jobs and logs via `git.cli`.
- Triages each job (lint · test · type/build · flaky/infra · quality gate) and fixes at the root, reproducing locally.
- Never green-washes: no blind reruns, no disabled checks; hard gates on every push and rerun; logs to `09-ci.md`.
- `respond` nudges you to run `green` first when CI is red.
- Code-writing commands add comments only for a non-obvious why; ticket IDs and MR numbers never go in comments.

### The pipeline half of the between-ship-and-merge window
`/flow:work:respond` covered the **human** signal in an open MR/PR (review threads). But the same window carries a **machine** signal `respond` never touched: the CI pipeline going **red** — lint, tests, type-check, build. A red pipeline can happen with **zero** review comments (where `respond` just stops), and green is usually a *precondition* for review anyway. Different signal, different loop.

New `/flow:work:green [mr-iid-or-url]`:

- **Fetch** the latest pipeline for the branch/MR and its failing jobs + logs via `git.cli` (`glab ci` / `gh pr checks` + `gh run view --log-failed`).
- **Triage** each job into lint/style · test failure · type/build · flaky/infra · quality-gate, pulling the recorded design "why" so a test failing on the *old* behavior is told apart from a real regression.
- **Fix at the root** — delegating to the flow's `agents`, reproducing locally with your `quality.*` commands (`style_fix`/`test`/`static_analysis`…) so it does not burn CI cycles, with the review gate on non-trivial diffs.
- **Hard gates** on every push and rerun, plus the cardinal rule: it **never green-washes** — no blind reruns, no disabling/skipping a check or loosening a threshold to force green. That is the machine analog of `respond` never resolving a thread: a green must mean the code is actually correct.

Cross-cutting (feat or bug), repeatable, logged to `09-ci.md`; does not advance `meta.json.phase`. `respond` now glances at the pipeline and nudges you to run `green` first when CI is red. **No new FLOW.md keys** — it reuses `git.*`, `quality.*`, `agents`, `autonomy.mode`, `domain_memory.*`. Mirrored across the opencode / Codex CLI / Gemini CLI adapters.

### Comment discipline when writing code
The code-writing commands (`/flow:feat:build`, `/flow:bug:fix`, and now `/flow:work:green` / `/flow:work:respond`) now carry an explicit rule: add a comment only for a non-obvious *why* (a constraint, the reason for a workaround, a subtle invariant), never to narrate what the code already says, matching the surrounding file's comment density. And the ticket ID, task/step number, or "for MR #N" **never** go into a code comment — that traceability belongs in the commit, branch and MR/PR, where it stays accurate, not in the source, where it rots. Stated as a principle in the work README and enforced at each editing step. Mirrored across the adapters.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.14.0...v0.15.0

## v0.14.0 — per-MR/PR review/validate gate (train shortcut closed)  ·  2026-07-17

**In short**
- Each `mrs[]` entry carries its own `phases_done`; `build`, `review` and `validate` record into the current entry.
- `/flow:feat:ship` §1 gates on the current MR/PR's own `phases_done` when the work has several MR/PRs.
- `/flow:feat:plan` seeds every entry with `phases_done: []`; hot-cuts in `build` §2.3 do the same.
- Single-MR/PR works and the whole bug flow are unaffected.

### The ship gate is now per-MR/PR, not per-work
`/flow:feat:ship` refused to publish unless `review` (and, above `XS`, `validate`) had run — but it checked the **work-level** `phases_done`, a single list per ticket. In a multi-MR/PR feature that list accumulates and never resets, so once the **first** MR/PR completed review/validate the gate passed **for free** on every later MR/PR. A train MR/PR could ship unreviewed just because an earlier sibling had been reviewed — precisely the shortcut the flow exists to prevent, and it bit exactly on the MR/PR that carried a defect.

Now each `mrs[]` entry carries its **own** `phases_done`:

- `/flow:feat:build`, `/flow:feat:review` and `/flow:feat:validate` record `build`/`review`/`validate` into the **current `in_progress` MR/PR's** entry, and their pre-flights require the previous phase on **that** entry.
- `/flow:feat:ship §1` gates on the current MR/PR's own `phases_done` when the work has more than one MR/PR — a sibling's review no longer satisfies it.
- `/flow:feat:plan` seeds every entry with `phases_done: []`; a hot-cut in `/flow:feat:build §2.3` inserts the new entry the same way.

Single-MR/PR works (all `XS`/`S`, and the whole `bug` flow) are unaffected — they keep using the work-level list.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.13.0...v0.14.0

## v0.13.0 — ticket-less start + `/flow:news`  ·  2026-07-17

**In short**
- `feat:start` and `bug:start` take an optional argument; with none they draft the work from the conversation.
- The draft can create the real tracker issue (always asks); otherwise the work proceeds local-only with a slug.
- New `/flow:news` prints changelog entries since your last version (`vX.Y.Z`, `N`, `all`); marker in `~/.claude/flow/`.
- New SessionStart hook `notify-update.sh` nudges once after a plugin version change.
- `plugin.json` gains `homepage`/`repository`; `CHANGELOG.md` ships with the plugin.

### `start` from a conversation, no ticket required
`/flow:feat:start` and `/flow:bug:start` now take an **optional** argument. Run them with **no argument** and, instead of stopping to demand a ticket, they synthesize the work from the conversation you just had — the same way `ship` builds the MR/PR body from the work log:

- **feat** distils title, summary, provisional acceptance criteria, the decisions you already closed while talking, and an estimated size.
- **bug** distils the symptom, severity/environment, reproduction, initial clues, and what you already found together investigating.

You confirm the draft, a slug becomes the work identifier, and it **offers to create the real tracker issue** from the draft (always asks — outward-facing, like the MR/PR gate). Decline, or no tracker configured → it proceeds local-only with the slug. Passing an identifier keeps the classic behavior unchanged.

Mirrored across the opencode / Codex CLI / Gemini CLI adapters.

### `/flow:news` — what changed since your version
New command that reads this bundled changelog and prints everything new between the version you were last on and the installed one (jump three versions → see all three). No args → the delta since you last ran it; `vX.Y.Z` → since that version; `N` → the last N entries; `all` → the lot. It tracks your "last seen" version in `~/.claude/flow/news-last-seen`.

A **SessionStart hook** (`notify-update.sh`) also surfaces a one-line nudge the first session after the plugin version changes, so you know to run `/flow:news`. It uses a separate marker and never eats the delta. Mirrored to the opencode / Codex CLI / Gemini CLI adapters as a pull-only command (they read the changelog `install.sh` drops in `~/.claude/flow/`; the auto-nudge is Claude Code-only).

### Discoverability
`plugin.json` now carries `homepage`/`repository`, and this `CHANGELOG.md` ships with the plugin — so users updating from the marketplace have a path to the notes.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.12.0...v0.13.0

## v0.12.0 — review effort ladder scales to xhigh/max by size + risk  ·  2026-07-17

**In short**
- `feat/review.md` and `bug/review.md` §2.0 use the full ladder `low < medium < high < xhigh < max`.
- Base by size: XS `medium`, S `high`, M `high`, L `xhigh`; `full` mode bumps `high → xhigh`.
- Sensitive surfaces raise one tier and force the panel: S/M sensitive at `xhigh`, L sensitive at `max`.
- The review output records the effort used; adapters phrase it as the maximum thoroughness the tool supports.

### Review effort scales to `xhigh`/`max` for the riskiest work

The size-scaled review (`§2.0`) capped the built-in `code-review` at `high`, leaving the two most thorough tiers unused. Now **risk — not just line count — buys the most thorough pass**.

#### Canonical (Claude Code)
`feat/review.md` and `bug/review.md` §2.0 use the full ladder `low < medium < high < xhigh < max`:

- Base by size: XS `medium`, S `high`, M `high`, **L `xhigh`** (was `high`).
- **Sensitive-surface bump** (auth/authorization, secrets, payments/billing, personal/sensitive data, public API/contract shape, DB migration): raise one tier and force the panel → S/M sensitive at **`xhigh`**, **L sensitive at `max`**.
- `full` mode bumps `high → xhigh`.
- The review output records the effort used, for traceability.

#### Adapters (opencode / Gemini CLI / Codex CLI)
Stay stack-agnostic: the flat "high effort" becomes *"escalated to the maximum thoroughness the tool supports for L-sized or sensitive-surface work"* — no Claude-specific flag names. Same graceful-degradation pattern as `work:watch`.

#### Notes
- No new `FLOW.md` keys — only the semantics of `review_depth` are enriched (documented in `FLOW.template.md`).
- The §6 adversarial verification is unchanged.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.11.0...v0.12.0

## v0.11.0 — /flow:work:respond, the review loop between ship and merge  ·  2026-07-17

**In short**
- New `/flow:work:respond [mr-iid-or-url]`: fetches open review threads via `gh`/`glab`.
- Triages each thread (question · nitpick · change request · design debate · out-of-scope · obsolete) and debates it.
- Implements agreed changes with `build`/`fix` mechanics; hard gates on every post and push; never resolves a thread.
- Repeatable per review round, logged to `08-feedback.md`; no new `FLOW.md` keys.

### `/flow:work:respond` — the review loop between `ship` and `merge`

The flow ended at `:ship` (open the MR/PR). This release adds the phase that was missing: the MR/PR is open, reviewers comment, a discussion happens on the code, and only after agreement do you decide whether to change something, defer it, or hold your ground.

`/flow:work:respond [mr-iid-or-url]` runs that round:

- **Fetches** the open threads via `gh`/`glab` (host-agnostic).
- **Triages** each: question · nitpick · change request · design debate · out-of-scope · obsolete.
- **Debates** with a reasoned position per thread, grounded in the rationale the flow already recorded (`03-design.md` ADR-light + `domain-memory`) instead of re-deriving it.
- **Implements** the agreed changes reusing `build`/`fix` mechanics (with the review gate for non-trivial diffs).
- **Replies** — hard gates on every posting and push, and it **never resolves a thread** (the reviewer's call).

Cross-cutting (feat and bug), repeatable (one run per review round), logged to `08-feedback.md`. No new `FLOW.md` keys — reuses `git.*`, `tracker.*`, `quality.review_skill`, `autonomy.mode`, `domain_memory.*`. Ships the canonical command plus faithful opencode / codex / gemini adapters.

**Full changelog**: https://github.com/mashware/flow-workflows/compare/v0.10.0...v0.11.0

## v0.10.0 — plan waves, MR-body ref hygiene, review idiom audit  ·  2026-07-13

**In short**
- `/feat:plan` numbers steps in topological wave order, so `n` is execution order.
- MR/PR bodies never emit the plan's `#n` (no more `#5 (closed)` auto-links).
- `/feat:review` §5.5 adds a blind idiom/primitive audit; reviewers are de-anchored from design rationale.

topological wave numbering in `/feat:plan` (`n` is execution order, no more "start at #5"); never emit the plan's `#n` in MR/PR bodies (kills the `#5 (closed)` auto-link); blind idiom/primitive audit in `/feat:review` §5.5 + de-anchoring of reviewers from design rationale. Merged via #11.

## v0.9.0 — manual-mode one-click handoff + autonomy for codex/gemini  ·  2026-07-08

**In short**
- Manual mode hands off each step as a one-click confirmation.
- Autonomy modes ported to the codex and gemini adapters.
- Merged via #10.

manual-mode one-click step handoff; autonomy ported to codex/gemini adapters. Merged via #10.

## v0.8.0 — the `flow` prefix  ·  2026-07-06

**In short**
- Every command lives under the `flow` prefix: `/flow:feat:start`, `/flow-feat-start` (opencode/Codex), Gemini nested.
- 67 adapter command files renamed; cross-references, README tables, `install.sh`, `PRIMITIVES.md`, `AGENTS.md` updated.
- 188 internal cross-references in the plugin normalized to `/flow:*`.
- Breaking for adapter users: `/feat-start` and `/feat:start` no longer exist.

Every command across the Claude Code plugin **and** the three adapters now lives under a single `flow` prefix, so typing `/flow` lists them all. Naming is mechanically derivable from Claude Code.

| Claude Code | opencode / Codex | Gemini CLI |
|---|---|---|
| `/flow:feat:start` | `/flow-feat-start` | `/flow:feat:start` |
| `/flow:work:status` | `/flow-work-status` | `/flow:work:status` |
| `/flow:save-knowledge` | `/flow-save-knowledge` | `/flow:save-knowledge` |
| `/flow:init` | `/flow-init` | `/flow:init` |

#### Changes
- **Adapters (#8)** — renamed 67 command files; opencode/Codex re-prefixed (`:` → `-`), Gemini nested under `flow/` (directory → `:` namespace) so it's now identical to Claude Code. Updated every cross-reference, README table, tree diagram, `install.sh` banner, `PRIMITIVES.md` and `AGENTS.md`.
- **Plugin + docs (#9)** — fixed the root README per-tool syntax, and normalized 188 internal cross-references in the canonical plugin (which mixed `/flow:bug:diagnose` with bare `/feat:build`) to `/flow:*`.

#### Result
Plugin, adapters and docs all agree on every command name. Zero un-prefixed or double-prefixed references remain.

> ⚠️ Breaking for adapter users: old invocations (`/feat-start`, `/feat:start`) no longer exist — use the `flow`-prefixed names above.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## v0.2.0 — GitLab/GitHub issues as selectable trackers  ·  2026-06-23

**In short**
- GitLab issues are a selectable tracker (`tracker.tool: glab`), alongside Jira, GitHub issues and Linear.
- `/flow:init` offers trackers without preselecting and auto-fills `tracker.view_cmd`, warning if the CLI is absent.
- `FLOW.template.md` documents per-tool `view_cmd` examples.

First tagged release of the **flow** plugin.

### What's new in 0.2.0
- **GitLab issues** added as a first-class, selectable task tracker (`tracker.tool: glab`), alongside Jira (`acli`), GitHub issues (`gh`) and Linear.
- `/flow:init` now offers the tracker options **without preselecting** (the git host does not determine the tracker — a GitLab repo may still track in Jira) and auto-fills `tracker.view_cmd` from the chosen tool, warning if the `gh`/`glab` CLI is missing.
- `FLOW.template.md` documents per-tool `view_cmd` examples.

Tracker integration stays **read-only and symmetric with Jira**: the flow reads the ticket at start; you create/assign issues yourself.

### How to upgrade
- **Claude Code plugin**: update `flow` from the plugin manager (`/plugin`). Your repo's `FLOW.md` is untouched.
- **Adapters (opencode/gemini/codex)**: pull and re-run `adapters/install.sh`.

To switch a project to GitLab: set `tracker.tool: glab` and `tracker.view_cmd: glab issue view {TICKET}` in its `FLOW.md` (or re-run `/flow:init`).
