# claude-skills

A small collection of [Claude Code skills](https://code.claude.com/docs/en/skills).

## Skills

### afk

An orchestrator for AFK agent workers: you choose the work, agents build it in parallel, and you merge. One project per tmux session. Tickets come from a local `.scratch` spec, a GitHub spec issue's sub-issues, or Linear: a parent issue's sub-issues or a project's issues. `/afk next` proposes a batch of unblocked tickets that won't collide with each other or with running workers (Gate 1), and offers to split any ticket that spans repos. Each ticket you approve gets its own worktree, branch, port slot and tmux window with an interactive `claude` worker. The repo's `docs/agents/afk.md` sets these up, and a deny list keeps the worker from force-pushing, pushing to base or merging.

`afk watch` then drives each worker through implement → verify → prepr → pr → review. It shows a dashboard, colours windows by state, and notifies you when a worker has a question, is blocked, stalls, trips a runaway limit, or has a PR Ready. Merging is up to you. Once a PR merges, the watcher removes the worker's worktree, branch and window, but only if the shell pane is idle and the worktree is clean. It then prompts you for the next batch, and once every ticket is done it closes the project, removing its state, and exits (a project landing on an integration branch stays open until you run `afk close`). A `hitl` ticket gets the same setup, but its worker runs in guide mode and helps you do the work yourself.

**Landing modes.** By default (`pr`) every ticket opens a PR you merge. With `afk init <spec> --land local`, workers never open a PR: after prepr, a critique phase runs the repo's reviewer CLIs (`reviewers` in `docs/agents/afk.md`) over the diff and fixes what they find, then the worker waits in review. When you approve in its session, it runs `afk land`, which squashes its branch into the target branch as one conventional commit. A later commit of the worker's own makes the approval stale, so it needs giving again. The target is the repo's base branch, or an integration branch given with `--target <branch>`: afk creates it from base, branches every worktree from it so a dependent ticket starts from landed work, pushes it after each land, and never pushes base. When every ticket has landed it tells you to open one PR from the integration branch to base. `afk drop <ticket> --discard` abandons work that won't land. Local mode trades away CI and PR review per ticket: the repo's pre-PR skill and the reviewer CLIs stand in for them, and the single PR from the integration branch gets CI and bot review once. See [`docs/adr/0001-local-landing-mode.md`](docs/adr/0001-local-landing-mode.md).

**Queue.** For a standalone ticket you'd like done but don't want to steer, `/afk enqueue <GitHub or Linear issue URL>` adds it, from any session, to a machine-wide queue that belongs to no project, to be worked unattended into a draft PR. It finds the ticket's clone from your working directory as `afk init` does, falling back to a `[repos]` registry in the queue's own `config.toml`, takes its type, model and effort from its `Type:` line or the repo's default (correctable with flags), and refuses a closed ticket, someone else's, a `hitl` one, or one whose repo has no clone or no afk config (a Linear ticket's repo is its `Repo:` line or `--repo`). `afk queue watch`, run in a tmux session named `afk-queue`, takes the oldest waiting ticket when no queue worker is running (`[queue] max_workers`, default 1), after checking it again: a closed or reassigned ticket is removed, a blocked one skipped. Its worker goes through implement, verify, pre-PR and local critique to a draft PR whose description ends with `## Questions for the engineer`, and fixes CI for up to `ci_rounds` (default 2). A ticket that spans repos isn't split: its worker runs `afk worktree <owner/name>` for a worktree on its branch in each other repo's clone, verifies, pre-PRs and critiques each, and opens one draft per repo, each linking its siblings. It never waits on you: questions and blockers become assumptions listed there. Each ticket's branch is its tracker's: on GitHub the one linked to the issue, made with `gh issue develop`, and on Linear the issue's `branchName`, which lets Linear's GitHub integration link the draft and move the issue through your team's workflow; the queue never sets a workflow state itself. Once the draft is open the ticket gets a comment linking every draft, the worker and all its worktrees are cleaned up, you get a notification without the bell, and the next ticket starts. A runaway worker, over a limit or `ticket_minutes` (default 240) under `[queue.limits]`, is told once to wrap up, pushing what it has to a draft; if it hasn't within a grace period, the ticket is abandoned, keeping only what it pushed, with a comment on the ticket and the bell. To answer a draft's questions, reply on the PR or the ticket and enqueue the ticket again: the next worker resumes on its pushed branch (the one linked to its GitHub issue, made with `gh issue develop` on the first pass, or a Linear issue's `branchName`), addresses everything since its last push, updates the same draft and rewrites its questions to list only what's still open (a ticket whose branch is gone starts afresh). `afk queue` shows the running ticket, the waiting ones in order and recent outcomes, `afk dequeue <ticket>` takes a waiting one off (`--abandon` abandons the running one), and `afk queue pause` / `resume` hold and release the queue. See [`docs/adr/0002-queue-is-not-a-project.md`](docs/adr/0002-queue-is-not-a-project.md).

Invoke with `/afk <init <spec> [--land <pr|local>] [--target <branch>] | next | frontier | start <ticket> | drop <ticket> --discard | watch | status | view | resume [<project>] | close [--force] | enqueue <issue URL> | queue [pause|resume|watch|tick] | dequeue <ticket> [--abandon]>`. The `afk` CLI must be on your PATH (see below).

### afk-setup

Onboards a repo for `afk`, once per repo. It inspects the repo and interviews you to write `docs/agents/afk.md` (base branch, gitignored files to copy, bootstrap, dev-server port and database isolation, verification recipes, task types), creates a `/pre-pr` skill mirroring CI if the repo has none, configures the installed reviewer CLIs (CodeRabbit, Copilot) for local-landing critique, then proves the config: a scratch worktree, bootstrap, the dev server started and stopped on a slot port, and each reviewer run headless over a trial diff, reporting exactly which step failed. On a new machine it also puts `afk` on PATH, adds a tmux snippet that colours worker windows by state, and checks for `notify-send`, skipping whatever is already done.

Invoke with `/afk-setup` from the repo.

### atomic-commits

A turn-based coding loop: plan a feature as a checklist of atomic commits, then build, stage, and land them one at a time with user review between each. The user is the gate — the agent stops only when there's something to review, and starts the next item the moment it's approved.

Invoke with `/atomic-commits <issue id or description of the work>`.

### brief

The entry point of **process**, a pipeline that does the daily process chores (PR status and feedback, review requests, Linear inbox, Slack, email, calendar invites, meeting action items, choosing the next tickets) and hands you one markdown brief. `/brief` runs `process run`, which takes every active project profile and runs each source's sweeper, triage, next-work (full runs only), and then the executor for whatever was approved silently, as headless `claude -p` phases. Each phase gets the profile's model and tool allowlist. Only the executor's may hold send tools, and no phase's may merge or approve. The brief groups each project into **Needs approval** (drafts queued for you), **Done silently** (what Claude did without asking), a collapsed **FYI** and, in a full brief, **Next work**. Items from a shared Slack workspace or Google account that no profile claims go under **Unsorted**. It is written to `$XDG_STATE_HOME/process/brief.md`, and every brief of the day is also archived in `briefs/<date>.md`. Drafts wait in the queue for you to approve, edit or skip in `proc`; the executor sends what you approved, and the next brief shows how it went.

Invoke with `/brief [--delta] [--project <name>] [--fixtures <dir>]`. `--delta` sweeps from each source's watermark and shows only what changed; `--fixtures process/fixtures` is a dry run with no network. Needs the `process` CLI on PATH and at least one profile (see below).

### dossier

Builds a dossier: a prioritized, verified reading list that makes you an expert in a problem space before any planning starts. You describe the problem and the direction (or give a Linear issue id); it fixes the scope (general best practice, or that plus the internal system), fans out one research agent per area of interest, opens every link, and publishes a Claude Doc with a where-to-start path, a tiered source table per area, "easy to get wrong" gotchas, and the open questions the reading answers. It makes no decisions and never asks you to: the reading is what lets you plan.

Invoke with `/dossier <problem and direction, or issue id>`.

### execute

The executor of process: the one phase allowed to send. `process execute` (which `proc` runs when you quit it) first applies your decisions from `decisions.jsonl`: an approval, with your edit if you made one; a skip, which enters the handled-item ledger; promote-to-silent, which adds the action type to the profile's autonomy overrides; and a reason you typed, which goes into the profile's **How to sweep** section word for word, with a Changelog line. Then, for each profile with approved entries, it runs `/execute` headless. That submits approved reviews (never an approving one) and posts approved replies through `process execute review` and `reply`, which send exactly the approved text, and fixes your own PRs in a scratch worktree, pushing only to the PR's own branch and never with force. It moves Backlog tickets whose promotion you approved to Todo, and starts the AFK workers you approved (see `next-work`). The executor holds no GitHub write tool of its own. It records each result (success with a link, or failure with the error) in `results.jsonl`, and the next brief shows them. `process run` also runs it after triage, so bot comments and collaborators' nits on your PRs, and conflicts that only need the base merged in, are fixed and pushed without asking. Human review comments get a drafted reply and fix for your approval.

Run by `process execute [--project <name>]` as `/execute <profile> [--dry-run]`.

### next-work

The next-work step of process: it proposes up to 5 tickets for you to start next, each with a one-line reason, and a separate AFK list of trivial tickets that doesn't count against them. Claude reads your Linear tickets (In Progress, Todo and Backlog, with their blockers and projects' target dates), and `process next` ranks them deterministically: fixes waiting on you on your own PRs first, then tickets In Progress or newly unblocked, then Todo by priority, the project's target date and age, and, only when Todo can't fill the slots, Backlog tickets proposed for promotion. In Staging tickets never take a slot. What counts as trivial comes from the profile's `[afk]` table (estimates and labels it names, none it excludes, unblocked). Promotions and AFK launches are queue entries for your approval in `proc`. Approving an AFK item makes the executor write it as a ticket in a local `afk` spec in the profile's workdir (`.scratch/process-<profile>/`), bind a tmux session of that name running `afk watch`, and `afk start` the worker, which opens a draft PR. At most `max_workers` (default 2) run at once; extra approvals wait for a free slot.

Run by `process run` with the full brief as `/next-work <profile> [--fixtures <dir>]`, or by hand the same way.

### open-pr

Opens a pull request and drives it to a human-reviewable state: resolves merge conflicts, gets the checks green (or excuses a failure with named evidence), then waits for AI reviewers, triages each comment as valid / invalid / not worth it / out-of-scope, and lands the valid fixes as atomic commits before resolving every thread. It never replies to human reviewers, never makes out-of-scope changes, and never merges — it just clears the automated gates. Hands off naturally from `atomic-commits`.

Invoke with `/open-pr [base branch]`, or let an agent reach it by name (AFK workers use it in their pr phase).

### protect-scope

Draws a hard line around a project, ticket, spec or diff, then cuts what's past it. It drafts a short scope block (Problem, Done when, Not doing) for you to correct, proposes cuts, merges and simpler approaches as one list, and applies only what you approve. The block goes at the top of the spec or ticket, where later agents check their work against it. Uses the rules in `worse-is-better`.

Invoke with `/protect-scope [ticket, spec, project or branch]`.

### sweep-calendar

The Calendar sweeper of process. It reads the next 14 days and turns each invite waiting on my RSVP into an item, noting overlapping events I accepted, external guests and whether my manager is in it. Triage drafts the RSVP and never proposes declining a meeting with external guests or my manager. Read-only.

Run by `process run` as `/sweep-calendar <profile> [--delta] [--fixtures <dir>]`.

### sweep-github

The GitHub sweeper of process. For one profile it reads my open PRs (mergeability, checks, review state, new comments) and the PRs requesting my review, maps each ask to an **item**, and stores it with `process emit`, which advances the profile's GitHub watermark. Read-only.

Run by `process run` as `/sweep-github <profile> [--delta] [--fixtures <dir>]`.

### sweep-gmail

The Gmail sweeper of process. It reads the inbox and classifies each thread by its latest message: an ask (triage drafts a reply), FYI, or noise (newsletters and notification mail, which triage labels and archives silently). Read-only. Gmail must be connected with modify scope for triage's archiving, and the profile's `noise_label` must already exist in Gmail.

Run by `process run` as `/sweep-gmail <profile> [--delta] [--fixtures <dir>]`.

### sweep-linear

The Linear sweeper of process. For one profile it reads unread notifications, mentions, and changes to scope, blockers or due dates on tickets I own or that block or are blocked by mine, and stores them as items. Linear's mirrored GitHub review requests carry the PR URL, so triage merges them with the GitHub item. Read-only: triage is the one that marks notifications read.

Run by `process run` as `/sweep-linear <profile> [--delta] [--fixtures <dir>]`.

### sweep-meetings

The meetings sweeper of process. For meetings I attended in the last 48 hours it reads the "Notes by Gemini" doc (following Drive shortcuts) and emits the action items I own. Meetings without a notes doc are skipped. Triage makes each action item a ticket in the team's Triage state, assigned to me and linked to the notes. Read-only.

Run by `process run` as `/sweep-meetings <profile> [--delta] [--fixtures <dir>]`.

### sweep-slack

The Slack sweeper of process. It reads mentions, DMs, unanswered questions in threads I posted in, and the profile's watchlist channels, and skips anything I already replied or reacted to. Triage turns immediate asks into Linear tickets assigned to me (silently, linking back) and drafts replies to questions. GitHub's review digest DM merges into the GitHub review requests. Read-only.

Run by `process run` as `/sweep-slack <profile> [--delta] [--fixtures <dir>]`.

### triage

The triage step of process. `process triage plan` applies every rule deterministically: it dedupes the same ask across sources, decides what needs me, sets autonomy and urgency, and never proposes a merge, an approving review, a prod action or declining a meeting with external guests or my manager. The first run also clears Linear notifications older than 7 days. Claude then writes the drafts (review comments, PR fixes and replies, Slack and email replies, RSVPs) and does the silent actions: it marks processed Linear notifications read, creates tickets for Slack asks and meeting action items after checking none exists, and labels and archives Gmail noise. Then `process triage commit` validates everything against the shared schema before it writes the queue and the handled-item ledger. An item that changes after it was handled comes back as a new version.

Run by `process run` as `/triage <profile> [--dry-run]`.

### worse-is-better

The rules an agent uses to do less: work is out unless a "Done when" outcome fails without it or it prevents a concrete, likely harm. Security, data loss and breaking what works are never traded away, but a claimed bug must be reproduced locally before it earns a change. It also compares versions of a change by complexity and size, scored with [`lizard`](https://github.com/terryyin/lizard) through `uvx`.

Agents load it themselves, and `open-pr`, the `afk` implement and critique phases, and `protect-scope` call it.

## Installation

Copy the skill folders into your skills directory:

```bash
# Personal (all projects)
cp -r afk afk-setup atomic-commits brief dossier execute next-work open-pr process protect-scope sweep-calendar sweep-github sweep-gmail sweep-linear sweep-meetings sweep-slack triage worse-is-better ~/.claude/skills/

# Or per-project
cp -r afk afk-setup atomic-commits brief dossier execute next-work open-pr process protect-scope sweep-calendar sweep-github sweep-gmail sweep-linear sweep-meetings sweep-slack triage worse-is-better <project>/.claude/skills/
```

Each skill is a folder containing a `SKILL.md` (plus any supporting files) — see the [skills documentation](https://code.claude.com/docs/en/skills) for details.

### Putting `afk` on PATH

The `afk` skill drives a CLI that both you and its worker agents call. `/afk-setup` symlinks it onto your PATH on first use; to do it by hand (Python 3.11+, `tmux`, `git` required; `gh` for GitHub specs, and the `linear` CLI, logged in, for Linear ones):

```bash
mkdir -p ~/.local/bin
ln -sf ~/.claude/skills/afk/afk.py ~/.local/bin/afk
afk   # prints usage
```

Its tests run with `python3 -m unittest` from the `afk/` folder. [`afk/e2e-checklist.md`](afk/e2e-checklist.md) is a manual end-to-end run of the whole loop with real tmux and `claude`.

### Setting up process

`brief`, the `sweep-*` sweepers, `triage`, `next-work` and `execute` drive the `process` CLI in the `process/` folder (Python 3.11+, stdlib only; `gh` and `claude` on PATH). It is not a skill itself, but it is copied alongside them. The way to set it up is [`proc init`](https://github.com/JohnnyMcGee/proc#readme): it installs the process skills and `process`, writes and validates a first project profile, and offers a fixtures dry run. Run it again for each further project.

Instead of `proc init`, set up by hand (this assumes the skills are already copied to `~/.claude/skills/`, and skips the dry run). Put `process` on PATH, then give it a profile per project:

```bash
ln -sf ~/.claude/skills/process/process.py ~/.local/bin/process
mkdir -p ~/.config/process/profiles
cp ~/.claude/skills/process/profiles/acme.md ~/.config/process/profiles/<project>.md   # then edit it
process profiles   # validates every profile and refuses one that grants a send tool
```

A profile is markdown with TOML front matter: the project's sources, repo, Linear team, Slack workspace and watchlist, Google account and manager, match rules for attributing items from a Slack workspace or Google account that several profiles share (each shared source is swept once per run), urgency rules (the only things marked urgent: a DM or mention from `urgency.people`, a mention of me in an `urgency.channels` channel such as `#incident-*`, and a review request labeled with one of `urgency.labels`), autonomy overrides, AFK rules, and a model and tool allowlist per phase. Its body is a **How to sweep** section and a **Changelog**. `process/profiles/acme.md` is an example. Keep your real profiles in `~/.config/process/profiles/`, not in this repo. The contract between phases (item, queue entry, decision, result, ticket, next work, profile) is `process/schema.json`. State lives in `$XDG_STATE_HOME/process/`: `queue.jsonl`, `decisions.jsonl` (appended by `proc`), `results.jsonl` (appended by the executor), the brief, and per profile its items, watermarks, ledger and `next.json`. AFK launches need `afk` and `tmux` on PATH. Only a profile's `[phases.execute]` may grant send tools, and no phase may grant a merge, an approval, a delete or a raw push. Tests run with `python3 -m unittest` from the `process/` folder.
