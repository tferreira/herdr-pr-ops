<div align="center">

# PR//OPS

**Pull request mission control for [Herdr](https://herdr.dev)**

Your pull requests and review requests on one board, in a popup over your
panes. One key starts a coding agent to review, re-check or ship a PR, in its
own Herdr pane.

<img src="assets/demo.gif" alt="PR//OPS: columns by state, swimlanes by repo, agents working on PRs" width="100%">

</div>

## Why

GitHub tabs pile up: your open PRs, the ones approved and waiting to ship, the
ones teammates asked you to review, and the ones where you need to check
whether your comments were addressed. PR//OPS puts all of them on one board
inside Herdr, shows which ones need you, and starts the agent that handles
each one in the right checkout.

## What you get

- **Two boards, columns by state, swimlanes by repo.**

  | tab | columns |
  |---|---|
  | **Mine** | In progress (agents on a branch with no PR yet) → Needs you (changes requested, comments to answer, CI failed, conflict) → In review → Ready to ship |
  | **To review** | New → Re-check (re-requested, replies in your threads, new commits after you requested changes, or your review request is still open) → Waiting on author |

- **One key does the obvious thing.** `enter` (or a double-click) jumps to
  the PR's agent, or starts the right one: a review, a re-check, or on your
  own PR an agent in its checkout, waiting for you. `r` reviews, `c` checks
  (re-checks others' PRs, reports on yours), `f` fixes feedback, CI and
  conflicts on yours, `d` ships approved PRs, `n` starts an agent on a
  GitHub, Jira, Linear, YouTrack or Sentry issue, or a blank one on a new
  branch. Every prompt is yours to configure.
- **Agents on the board.** Each card shows the agent working on that PR:
  spinner while working, a pulsing `?` when it waits on
  you, `✓` when done, and `deploying` instead of `working` for a ship.
  Agents you started by hand count too, matched by their
  title, their folder's branch and, for Claude Code, the PR URLs, worktree
  paths, branches and ticket IDs in their recent session. `enter` jumps to the
  agent's pane.
- **Notifications** for new review requests, PRs to re-check, and approvals,
  change requests, CI failures, conflicts and questions on your PRs.
- **Fast and cheap on the GitHub API.** A light scan every minute takes
  about 2 seconds and costs about 7 GraphQL points; full detail is fetched
  only for PRs that changed, and not for snoozed ones until they change or
  you show them. `R` refetches everything in about 3 seconds.
- **No dependencies.** Node 18+ and the GitHub CLI.

<table>
<tr>
<td><img src="assets/review.png" alt="To review board"></td>
<td><img src="assets/task.png" alt="Start an agent on a ticket"></td>
</tr>
<tr>
<td align="center"><sub>To review: new, re-check, waiting on author</sub></td>
<td align="center"><sub><code>n</code>: start an agent on a ticket</sub></td>
</tr>
</table>

## Install

Requirements: macOS (Linux should work but is untested, so the manifest
doesn't list it yet), [Herdr](https://herdr.dev) 0.9+, Node 18+, an authenticated
[GitHub CLI](https://cli.github.com) (`gh auth login`), and a
[Nerd Font](https://www.nerdfonts.com) 3.5 or later in your terminal for the
icons (or set `"icons": "text"`).

```sh
herdr plugin install tferreira/herdr-pr-ops
```

The install binds the board to `prefix+d` (`prefix+alt+d` if that is taken)
in a marked block at the end of Herdr's `config.toml`, and leaves the file
alone if you already bound it. To pick your own key, run
`herdr plugin action invoke tferreira.herdr-pr-ops.remove-keybinding` and add:

```toml
[[keys.command]]
key = "prefix+alt+p"
type = "plugin_action"
command = "tferreira.herdr-pr-ops.open"
description = "PR//OPS"
```

Press `prefix+d`. The first time, a setup screen finds what it can by itself
and you mostly press `enter`:

- **orgs:** the owners of PRs you were involved in lately; the busiest one is
  ticked, personal and side orgs are not;
- **clones:** folders under `~` holding clones from those orgs, so agents
  start in the right repo;
- **tracker:** a Jira, Linear or YouTrack URL your coding agent is already
  connected to (its MCP config), or one you type.

It only reads `gh`, your folders and your agent config files, and writes the
plugin's `config.json`. Change anything later with `,` on the board, or run
the setup again with `herdr plugin action invoke tferreira.herdr-pr-ops.setup`.
Every setting is in [Settings](#settings).

<img src="assets/setup.png" alt="First-run setup" width="100%">

Want to look around first? `herdr plugin action invoke tferreira.herdr-pr-ops.demo`
opens the board with fake data; nothing is fetched or launched.

Update by running the install command again (see [CHANGELOG.md](CHANGELOG.md)
for what changed); remove with the `remove-keybinding` action, then
`herdr plugin uninstall tferreira.herdr-pr-ops`.

## Keys

| key | action |
|---|---|
| `←→↑↓` (or `hjkl`) | move between columns and PRs |
| `tab`, `1`, `2` | switch Mine / To review |
| `r` | review: new agent in a worktree at the PR head |
| `c` | check. To review: were your comments addressed? Mine: a report-only status (feedback, CI, conflicts, approvals). Reuses an idle agent already on the PR |
| `f` | fix, on your own PR: get it ready (fix feedback, CI, conflicts; draft replies). Reuses an idle agent already on the PR |
| `d` | ship an approved PR (CI green, nothing to answer, no conflict), or every marked PR |
| `space`, alt+click | mark a ready PR for a multi-ship; marks are numbered in shipping order, `esc` clears them |
| `x` `x` | stop the card's agent (press twice). The PR stays on the board; see below for what is cleaned up |
| `e` | rename an In progress card (no PR yet). `ctrl+u` clears; saving it empty brings back the agent's own title. The name is forgotten once the card's PR is open |
| `enter`, double-click | jump to the PR's agent. No agent yet: review a new PR, re-check one with news since your review, or on your own PR start an agent in its checkout with no prompt and jump to it once it is up (any other key cancels the jump). Does nothing on PRs waiting on their author |
| `o` | open the PR in the browser |
| `y` | copy the PR URL (to the screen you look at, also over `herdr --remote`) |
| `z` / `s` | snooze until the PR changes / show snoozed |
| `n` | new task from a ticket: GitHub, Jira, Linear, YouTrack or Sentry (`tab` picks the tracker for a bare `PROJ-123`). Anything else is a blank agent on a branch of that name; `enter` on an empty box, one on a `scratch-<date>` branch |
| `a` | agent for new launches: Claude Code, Codex, ... (the ones installed; shown in the header) |
| `/` | filter by repo, title or author |
| `R`, `F5` | full rescan |
| `,` | settings: edit `config.json` in `$EDITOR` |
| `?` | help |
| `q`, `esc` | close |

Alt+click a card to mark it (Herdr popups keep plain clicks and the wheel
for themselves); double-click it, or alt+double-click in a popup, for
`enter`. The bottom bar always shows the keys that apply to the
selected PR; when `enter` does the same as `r` or `c`, they share a chip
(`↵ r REVIEW`).

## How agents are started

- **Reviews** (`r`, `c`) fetch `refs/pull/<N>/head` into a branch `pr-<N>` and
  open it as a Herdr worktree inside your clone
  (`<clone>/.claude/worktrees/pr-<N>`, where Claude Code keeps its own), so
  your own checkout is never touched. The plugin adds that folder to the
  clone's `.git/info/exclude` when git does not ignore it yet. A re-check moves a clean review worktree to
  the new head and reuses the agent if it is still open.
- **Your own PRs** (`enter` for an agent with no prompt, `c` for a status
  report, `f` to fix) prompt the agent already on the PR when it is idle;
  otherwise they open your existing checkout of the PR's branch
  (fast-forwarded to origin when clean) or a new worktree of it. The status
  check only reports; the fix shows you everything before committing,
  pushing or posting.
- **Stopping** (`x` twice) closes the agent's pane, or its tab when it is
  the only pane (Herdr closes a workspace with its last tab). A clean review
  worktree (`pr-<N>`) is removed too; its branch stays. Task and fix
  worktrees hold your work and are never removed, nor are main clones.
- **Ships** (`d`) open a tab in the repo's workspace. Marked PRs ship
  together: one agent per repo, given all of that repo's PRs in marking order
  (`{url}` and `{urls}` hold the space-separated URLs). Each shipped card
  shows that agent, a rocket, and the PRs shipping with it (`WITH #1873`);
  `enter` on any of them jumps to the agent.
- **Tasks** (`n`) create a worktree on a branch named after the ticket, from
  the remote default branch, and ask the agent for a plan before any code.
  A blank agent gets the same worktree on the branch you named (an existing
  one is reused) and no prompt; its card keeps the name you typed.
  Ctrl+click an issue link (GitHub, Jira Cloud, Linear, YouTrack Cloud,
  Sentry) in any Herdr pane to open the task box prefilled.

**Agents.** Built around Claude Code, and tested with Codex; any Herdr agent
kind works. `a` switches the agent new launches start; your `prompts` go to
your default agent only, since they may name its skills, and the others get
the built-in prompts or their own `agentPrompts`. Agents the board starts are always on
the right card. For agents you start by hand, Claude Code's session history
is read for evidence (PR URLs, branches, ticket IDs); other agents are
matched by their title and their folder's branch only.

**Untrusted PRs.** Reviews run your agent on the PR's code, description and
comments. On a public repo, a stranger's PR can carry text written to steer
an agent. The default prompts never merge or push without asking you, but
mind what your agent may run unattended before reviewing PRs from outside
your team.

Fetches go over HTTPS with `gh`'s token, so they work without an SSH agent
and despite `url.<ssh>.insteadOf` rewrites. Local clones are found as
`<repoRoot>/<repo name>`; without one, the repo is cloned into the first
`repoRoots` folder that exists before the agent starts, with `origin` set the
way `gh repo clone` would (`gh config get git_protocol`).

## Settings

Press `,` on the board, or edit
`$(herdr plugin config-dir tferreira.herdr-pr-ops)/config.json`. Every key is
optional and changes apply on the next scan.

```json
{
  "orgs": ["acme"],
  "excludeRepos": ["acme/legacy"],
  "repoRoots": ["~/code"],
  "repos": { "acme/api": "~/work/api" },
  "pollSeconds": 60,
  "sound": true,
  "agentKind": "claude",
  "icons": "nerd",
  "worktreePath": "{repo}/.claude/worktrees/pr-{number}",
  "taskWorktreePath": "{repo}/.claude/worktrees/{slug}",
  "jiraUrl": "https://acme.atlassian.net",
  "linearUrl": "https://linear.app/acme",
  "youtrackUrl": "https://acme.youtrack.cloud",
  "defaultTracker": "jira",
  "sentryOrg": "acme",
  "sentryProjects": { "frontend": "web" },
  "trackers": [
    { "name": "shortcut", "label": "Shortcut story",
      "urlPattern": "^https://app\\.shortcut\\.com/[^/]+/story/(\\d+)",
      "idPattern": "^sc-\\d+$", "link": "https://app.shortcut.com/acme/story/{id}" }
  ],
  "prompts": {
    "review": "/my-review-skill {url}",
    "recheck": "Were my review comments on {url} addressed? ...",
    "status": "Check the status of my pull request {url} and report only. ...",
    "address": "Get my pull request {url} ready. ...",
    "deploy": "/release {url}",
    "ticket": "Work on {label} {id}{urlNote}. ...",
    "github": "Work on GitHub issue {id}{urlNote}. ...",
    "sentry": "Investigate Sentry issue {id}{urlNote}. ..."
  }
}
```

| key | default | |
|---|---|---|
| `orgs` | all | only PRs from these GitHub orgs |
| `excludeRepos` | none | `owner/name` repos to hide |
| `repoRoots` | `~/code`, `~/src`, `~/projects`, `~/repos`, `~/git`, `~/dev` | where clones live |
| `repos` | | explicit `owner/name` → path |
| `pollSeconds` | `60` | scan interval |
| `sound` | `true` | `false`: notifications pop up without a sound |
| `openLinks` | `auto` | `o` / `f`: `browser`, `copy` (OSC 52 to your terminal's clipboard), or `auto` (copy on a machine without a display, like plain SSH) |
| `agentKind` | `claude` | default agent, any [Herdr agent kind](https://herdr.dev) |
| `agents` | `auto` | agents `a` switches between; `auto` finds Claude Code, Codex, Gemini, OpenCode, Cursor, Copilot, Amp and Qwen on the PATH |
| `agentArgs` | Codex: `-c check_for_update_on_startup=false` | extra command-line arguments per agent kind, e.g. `{ "claude": ["--model", "opus"] }` |
| `agentPrompts` | `{}` | prompts for the other agents, by kind: `{ "codex": { "review": "..." } }`; without one they get the built-in prompts, never `prompts` |
| `worktreePath` | `{repo}/.claude/worktrees/pr-{number}` | review and fix worktrees; `{repo}` is the clone's path. `{repo}-pr{number}` puts them next to the clone |
| `taskWorktreePath` | `{repo}/.claude/worktrees/{slug}` | task worktrees (`n`); `{slug}` is the ticket, e.g. `proj123` |
| `icons` | `nerd` | `nerd`: [Nerd Font](https://www.nerdfonts.com) icons (3.5+ for the Claude and OpenAI logos); `text`: plain Unicode for any font |
| `prompts.*` | plain-language prompts, no skills needed | point them at your own skills or slash commands. PR prompts get `{url}` `{urls}` `{repo}` `{number}`, task prompts `{id}` `{url}` `{urlNote}` |

The default prompts are plain instructions any agent can follow: reviews and
re-checks work through `gh`, ships follow the release process the agent finds
in the repo (README, CONTRIBUTING, CLAUDE.md, CI config) and always ask before
merging, and tickets use `gh` for GitHub issues and the agent's own tools
(MCP) for other trackers, or ask you to paste the ticket.

Skills or slash commands are nice to have, not needed: a review skill with
your team's checklist gives more consistent reviews than the generic prompt,
and a release skill knows your deploy steps instead of working them out from
the repo each time. Point the prompts at them, e.g.
`"review": "/my-review {url}"`, `"deploy": "/release {urls}"`.

### Trackers

| tracker | recognised | branch / worktree |
|---|---|---|
| GitHub | `https://github.com/o/r/issues/12`, `o/r#12` | `issue-12`, `<clone>-issue12` |
| Jira | any `…/browse/PROJ-12` URL | `PROJ-12`, `<clone>-proj12` |
| Linear | `https://linear.app/<team>/issue/ENG-12…` | `ENG-12`, `<clone>-eng12` |
| YouTrack | any `…/issue/PROJ-12` URL | `PROJ-12`, `<clone>-proj12` |
| Sentry | `…sentry.io/issues/123`, short IDs like `API-1A` or `MY-API-1A` | `API-1A`, `<clone>-1a` |
| yours | `trackers` entries: `urlPattern` (group 1 = id), `idPattern`, `link` (`{id}`), `prompt` | |

A bare `PROJ-123` could be Jira, Linear or YouTrack: it goes to
`defaultTracker`, or the first of those whose base URL you set, and `tab` in
the task box cycles through the alternatives. A key whose prefix is a repo
name or a `sentryProjects` key reads as a Sentry short ID. Each tracker uses
`prompts.<name>` when set, else `prompts.ticket` (`{label}`, `{id}`, `{url}`,
`{urlNote}`).

Only the first word is read as the ticket, so a tracker's "copy ID and
summary" works as pasted: in `CORE-12 api: fix login`, the rest names the
card and is added to the prompt, and a leading `<repo>:` that matches a
clone preselects that repo.

## Remote machines (`herdr --remote`)

Install PR//OPS only on the machine that runs the Herdr server, with Node,
`gh`, your clones and your agent. The machine you attach from needs no
plugin: it only draws the board.

- Attach with `herdr --remote <host> --remote-keybindings server`, so
  `prefix+d` (bound on the server at install) works there too.
- `y` copies the PR link to the clipboard of the screen you look at. `o` and
  `f` open the browser on the server machine.
- The icons need a Nerd Font on the attaching machine's terminal as well.

## Rules worth knowing

- **To answer** counts open review threads where someone else spoke last,
  plus top-level comments and comment-only reviews from others since your
  last push, comment or review. Bots are ignored.
- **Changes requested** stops needing you once every reviewer who requested
  changes has a pending review request again; the PR waits In review.
- **CircleCI approval jobs** waiting "on hold" count as passing CI.
- PRs you approved leave To review unless you are re-requested.
- **Approvals** on a Ready to ship card count reviewers whose latest verdict,
  among the PR's last 20 reviews, is an approval.
- **In progress** holds work that has no PR yet: tasks started with `n`, and
  any agent sitting on a feature branch (not main/master) of a repo in your
  `orgs`. The card shows the ticket or branch and the agent's own title; once
  the agent opens a PR, the PR card takes over.
- A PR that leaves the lists (merged, closed, or approved by you) keeps its
  card in the last column, tagged `⛙ MERGED`, `✕ CLOSED` or `✓ YOU APPROVED`,
  while an agent is on it, so you can follow a deploy or a review to the end.
  It goes when the agent's pane closes, at most a day later.

## Development

```sh
herdr plugin link /path/to/herdr-pr-ops
node bin/dashboard.js --demo                       # the board with fake data
node bin/dashboard.js --demo --snapshot 150x36 mine   # print one frame
sh tools/screenshots.sh                            # regenerate assets/
```

| file | |
|---|---|
| `bin/dashboard.js` | the board |
| `bin/daemon.js` | poller and notifications |
| `bin/launch.js` | worktrees, panes and agents |
| `bin/open.js` | actions and startup hook |
| `bin/configure.js` | the key binding in Herdr's config.toml |
| `bin/stop.js` | stop an agent and tidy its tab or review worktree |
| `lib/github.js` | GraphQL queries and column rules |
| `lib/tickets.js` | trackers, ticket parsing, local repo discovery |
| `lib/header.js` | the animated logo band |
| `lib/marks.js` | agent marks |
| `lib/gitinfo.js` | repo and branch of a directory |
| `lib/agentlink.js` | which PR each agent is working on |

## Changes

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT
