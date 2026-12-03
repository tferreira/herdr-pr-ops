# Changelog

Versions follow [semantic versioning](https://semver.org). Before 1.0 the
board, keys and config can still change between minor versions.

## 0.13.0 - 2026-12-03

### Added
- Ready to ship cards show how many reviewers approved (`2 APPROVALS`),
  counting each reviewer's latest verdict among the last 20 reviews.
- `"sound": false` in `config.json` keeps notifications silent.

### Fixed
- A comment that opens with an HTML comment (`<!-- ... -->`) no longer
  counts as one to answer. Bots mark the status card they edit in place that
  way, and some post from a plain user account the bot check misses.

## 0.12.1 - 2026-12-02

### Fixed
- `enter` on a PR being deployed jumps to the deploy agent. Before, an
  earlier agent on the same PR that was done took `enter` and the card's
  badge.

## 0.12.0 - 2026-11-27

### Added
- A ticket pasted with its summary (YouTrack's or Jira's "copy ID and
  summary", `CORE-12 api: fix login`) starts a task on that ticket. Only the
  first word is read as the ticket; the rest names the card and is added to
  the agent's prompt, and a leading `<repo>:` that matches a clone
  preselects that repo. Before, the whole line became a blank agent's
  branch name.

## 0.11.0 - 2026-11-26

### Added
- Blank agents: anything in the `n` box that is not a ticket names a branch,
  and the agent starts in a worktree on it with no prompt (`enter` on an
  empty box: a `scratch-<date>` branch). The card keeps the name you typed.
- `enter` on your own PR with no agent starts one in the PR's checkout with
  no prompt and jumps to it once it is up.
- Double-click a card (alt+double-click inside a Herdr popup) for `enter`.

### Changed
- Faster GitHub scans: a full rescan (`R`) takes about 3 s instead of about
  10, a regular scan about 2 s. The three searches and the PR details are
  fetched in parallel; PRs your agents worked on that were merged or closed
  long ago are no longer fetched again on every scan; snoozed PRs keep their
  last detail until they change or you show snoozed PRs.
- Scans every 60 s instead of 180 (`pollSeconds`), and opening the board
  rescans when the last scan is over 15 s old. An `R` pressed during a scan
  runs right after it instead of being dropped.
- On your own PRs, `c` now checks (the report-only status that `enter` ran
  before) and `f` fixes (what `c` did). `f` no longer opens the PR's changed
  files; `o` still opens the PR.

## 0.10.6 - 2026-11-17

### Fixed
- An agent started by hand in a worktree on its own branch left In progress
  and showed on another PR once it had reviewed or discussed that PR (say,
  after a `/review <url>` in its pane). Such an agent now stays on its
  branch; only its terminal title can still link it to another PR.

## 0.10.5 - 2026-11-16

### Fixed
- A PR where you are still a requested reviewer by name showed as waiting on
  its author once you had replied in a thread: GitHub counts the reply as a
  review but keeps the request open. Such a PR now stays in Re-check, tagged
  "still requested", until the request is gone.

## 0.10.4 - 2026-11-13

### Fixed
- A launch could fail with "did not react to the prompt" while the agent was
  up, with the prompt typed in its input box and only Enter missing. A
  stalled agent that still reads as idle now gets one Enter before the
  launch gives up (never one at an approval or trust dialog, which reads as
  blocked).
- That failure stayed on the card after you pressed Enter in the pane
  yourself. It now clears as soon as the agent in that pane is working.

## 0.10.3 - 2026-11-05

### Fixed
- A launch whose agent never came up still showed as started. A codex that
  macOS holds at launch (seen after Homebrew upgrades) leaves only its
  command line in the pane, which Herdr reads as an idle codex, so the
  prompt sat under it with nothing running. The prompt is now sent with
  Herdr's `--wait`: when the agent shows no sign of working within 25
  seconds, the launch fails with "codex did not react to the prompt, it may
  be stuck starting: check that `codex --version` runs".

## 0.10.2 - 2026-11-04

### Fixed
- A review, re-check, fix or deploy on a repo with no local clone started the
  agent in `~`, where Claude Code stops on its "trust this folder?" prompt,
  so the launch failed as not ready. The repo is now cloned into the first
  `repoRoots` folder that exists (over HTTPS with `gh`'s token, `origin` set
  to gh's `git_protocol`), and the agent starts in a worktree of it as for
  any other repo. With no `repoRoots` folder on disk, the launch fails saying
  so.

## 0.10.1 - 2026-11-04

### Fixed
- A task whose agent renamed its branch to a name that does not start with
  the task's branch (`sentry-123` -> `fix-login`) stayed on `NO PR YET` after
  its PR opened. A PR on the branch of the task's own worktree now links,
  whatever the branch is called.
- Sentry short IDs whose project slug has dashes (`MY-API-1A`) were not
  recognised as Sentry issues. The suffix now follows the last dash, and the
  project used to pick the repo is the full slug (`my-api`).

## 0.10.0 - 2026-10-29

### Added
- `e` renames an In progress card. Until a PR exists, the card shows the
  agent's terminal title, which can stay a bare `CORE-123 YouTrack issue`
  for days. The name is kept per repo and ticket in `ui.json`, so it
  survives agent restarts, and dropped once an open PR in the repo has the
  ticket in its branch or title (the PR card shows the PR's title). Saving
  it empty brings back the agent's title.

## 0.9.1 - 2026-10-15

### Fixed
- When gh stopped sending a token (seen right after a `gh auth login`), the
  header showed a bare `SYNC ERROR` while GitHub rate-limited the office IP,
  and each failed scan doubled the wait, up to 30 minutes. The header now
  says `GH AUTH LOST`, `r` points to `gh auth status`, and scans keep their
  normal pace so a fixed login shows on the next one.

## 0.9.0 - 2026-10-14

### Added
- `d` launches a rocket across the header: a 🚀 sparkles in after the
  tagline, ignites, and flies a wobbly path off the right edge in white
  smoke. It plays only when a deploy actually starts, and is gone at rest.

### Fixed
- Emoji in U+1F680-1F6C5 (🚀 and friends) were counted as one column,
  shifting the rest of their line.

## 0.8.6 - 2026-10-13

### Fixed
- A task stayed In progress with `NO PR YET` after its agent opened the PR
  when the agent had renamed the branch (`PROJ-12` -> `PROJ-12-fix-login`).
  A task now also links to the PR of the branch its worktree is on, if that
  branch starts with the task's branch and its PR has not shipped. The PR is
  saved with the task, so the link holds after the PR merges.

## 0.8.5 - 2026-10-09

### Fixed
- `o` / `f` copied the link with `NO BROWSER ON THIS MACHINE` on a Mac in
  front of you when the Herdr server had once been started over SSH: plugins
  inherit that session's `SSH_*` variables long after it ends. With
  `openLinks: "auto"`, links are now copied only while a remote login is
  active (`who`).

## 0.8.4 - 2026-10-09

### Fixed
- Stopping an agent (`x`) while it was still starting left the card on
  `STARTING AGENT` for over a minute, then `LAUNCH FAILED`: the launch kept
  waiting on the closed pane and retried it. Stopping now cancels the launch
  and clears the card. `x` on a card that is still launching, with no agent
  yet, cancels the launch; on a failed launch it clears the error.

## 0.8.3 - 2026-10-09

### Changed
- A PR with changes requested moves from Needs you to In review, as
  `re-review requested`, once every reviewer who requested changes has a
  pending review request again. GitHub keeps the PR on "changes requested"
  until those reviewers approve, so it used to stay in Needs you while
  waiting on them.

## 0.8.2 - 2026-10-09

### Fixed
- Resolving or reopening a review thread did not update the board until a
  full scan (`R`): a PR kept its `⁇ N TO ANSWER` badge and stayed in Needs
  you. The light scan now also reads which threads are resolved, which
  roughly doubles its cost, to about 7 GraphQL points.

## 0.8.1 - 2026-10-07

### Fixed
- An agent started by hand in a clone left on the branch of a merged or
  closed PR took that branch's ticket (PROJ-123 from `PROJ-123-...`) on its
  In progress card. It now shows under the repo name, without the branch.

## 0.8.0 - 2026-10-07

### Changed
- Worktrees go inside the clone, in `.claude/worktrees/` (`pr-<N>` for
  reviews and fixes, the ticket slug for tasks), where Claude Code keeps its
  own, instead of next to it. The folder is added to the clone's
  `.git/info/exclude` when git does not ignore it yet. Existing worktrees
  are still found by branch; `worktreePath` and `taskWorktreePath` bring the
  old layout back.

### Fixed
- Agents working in a worktree under `.claude/worktrees/` were not matched
  to the PR of that worktree's branch.

## 0.7.0 - 2026-10-07

### Added
- A working deploy agent's badge reads `deploying` instead of `working`,
  and its cards carry a rocket (`⇡` with `icons: "text"`), also after the
  PR merges. When one deploy ships several PRs, each card lists the others
  (`WITH #1873`).

### Fixed
- A deploy of several marked PRs showed its agent on only one card; it now
  shows on each, and enter on any of them goes to it.

## 0.6.0 - 2026-10-07

### Added
- `a` switches the agent that new launches start between the installed
  ones (Claude Code, Codex, ...), shown in the header and remembered. Your
  `prompts` go to your default agent only; others get the built-in prompts
  or their own `agentPrompts`. `agents` config lists them by hand.
- `agentArgs` config: extra command-line arguments per agent kind.

### Fixed
- Codex's update dialog at startup took the board's prompt as its answer
  and started an upgrade; Codex now starts with its update check off.

### Changed
- The manifest lists macOS only until the plugin is tried on Linux.

## 0.5.0 - 2026-10-07

### Added
- Works over `herdr --remote`: `y` copies the PR link to the clipboard of
  the screen you look at (OSC 52), and also to the server's. On a machine
  without a display, `o` and `f` copy instead of opening a browser.
  `openLinks` config (`auto`, `browser`, `copy`).

### Changed
- Icons are Nerd Font icons for everyone, including the Claude and OpenAI
  logos (Nerd Fonts 3.5 or later). `"icons": "text"` uses plain Unicode for
  terminals without a Nerd Font. Replaces the `glyphs` setting.

### Fixed
- Stopping (`x`) the agent whose tab the board was opened from closed the
  board too (Herdr closes a popup with its tab); the board now reopens.

## 0.4.3 - 2026-10-06

### Fixed
- An agent in a main clone was matched to the PR of whatever branch that
  clone still had checked out. Claude Code's per-entry metadata (`gitBranch`,
  `cwd`, ...) no longer counts as evidence, the checkout's branch no longer
  counts for merged or closed PRs, and titles like "PR 1617" count.
  `AGENTLINK_DEBUG=1` prints the scores.

## 0.4.2 - 2026-10-06

### Fixed
- New commits on a PR where your review request is still open (a comment-only
  review keeps it open) now go to Re-check instead of Waiting.

## 0.4.1 - 2026-10-06

### Fixed
- A task's agent could still leave In progress for an unrelated PR its
  investigation mentioned. Agents started with `n` now stay on their task
  until a PR exists for the task's own branch.

## 0.4.0 - 2026-10-06

### Added
- `x` `x` stops the card's agent: closes its pane, or its tab when alone, and
  removes a clean review worktree. The PR stays on the board.
- Mine has an In progress column: tasks started with `n` and agents on a
  feature branch of your orgs' repos that has no PR yet, titled by the
  agent's own terminal title. `enter` jumps, `o` opens the ticket.
- Merged, closed and approved-by-you PRs keep their card while an agent is
  on them (tagged, last column, up to a day), so deploys and reviews stay
  reachable from the board. "Merged" notification for your PRs.
- Tasks show on the board as soon as they launch ("starting agent"), and a
  failed launch stays as a card with the reason; `enter` retries.

### Fixed
- Starting a task opened a tab but no agent ("branch is not defined").
- A task's card vanished once its agent started (task records were matched
  as PRs), and briefly showed twice while launching.

### Changed
- Re-check only for signals meant for you: re-requested, replies in your
  threads, or new commits after you requested changes. New commits after a
  comment or a dismissed review leave the PR in Waiting, tagged "new commits".

## 0.3.0 - 2026-10-06

### Added
- First-run setup screen: detects your orgs (from PRs you were involved in),
  clone folders under `~`, and the Jira, Linear or YouTrack URL your coding
  agent is connected to; `enter` saves them to `config.json`. The `setup`
  action reruns it.
- The install binds the board to `prefix+d` (or `prefix+alt+d`) in a marked
  block of Herdr's `config.toml`; `keybinding` and `remove-keybinding`
  actions.

## 0.2.0 - 2026-10-06

### Added
- `enter` does the obvious thing: jump to the PR's agent, or start one. A
  review for new PRs, a re-check for PRs with news since your review, a
  report-only status check (`prompts.status`) on your own PRs. Nothing on PRs
  waiting on their author.
- `c` on your own PR gets it ready: review feedback, CI, conflicts
  (`prompts.address`). Fixes or drafts replies, shows you before committing,
  pushing or posting.
- Multi-ship: `space` or alt+click marks ready PRs in shipping order, `d`
  ships them all, one agent per repo. `{urls}` prompt placeholder.
- Ticket trackers: GitHub Issues, Jira, Linear, YouTrack and Sentry built in,
  your own via `trackers`. Bare `PROJ-123` goes to `defaultTracker`; `tab`
  in the task box cycles the alternatives. Ctrl+click handlers for all five.
- Agent marks on cards; drafts drawn dashed and dim with GitHub's
  draft icon.
- Header warning when a list holds more than the 100 PRs one search page
  returns.
- `debugInput` config: log raw key and mouse input to `plugin.log`.

### Changed
- Agents are matched to PRs by evidence (title, cwd branch, and for Claude
  Code the PR URLs, worktree paths, branches and ticket IDs in the recent
  session), one PR per agent. A hand-started agent working in a worktree
  from the main clone now shows on the right card.
- Key bar: when `enter` does what `r` or `c` does, they share a chip.
- Default ship prompt handles several PRs; ticket prompts ask you to paste
  the ticket when the agent has no access to the tracker.
- `r` and `c` prompt an idle agent already on the PR instead of starting one.

### Fixed
- Fetching PR heads failed with "Permission denied (publickey)": plugin
  processes run in the Herdr server without an SSH agent. Fetches now use
  HTTPS with `gh`'s token, also past `url.<ssh>.insteadOf` rewrites.
- Launch errors ending in `\r` hid their own text in the footer.
- Approved PRs with unanswered comments showed as ready to ship.

## 0.1.0 - 2026-10-06

First release: Mine and To review boards (columns by state, swimlanes by
repo), one-key review, re-check, ship and ticket agents in Herdr panes,
background poller with notifications, incremental GitHub scans, demo mode.
