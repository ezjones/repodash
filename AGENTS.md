# RepoDash

A live dashboard of every git repo under `~/gitrepos`: status cards in a grid, a free canvas
you can arrange and group, and a kanban board. One static Go binary (standard library only)
serving one embedded HTML page. Everything the page shows is configurable in a JSON file that
people and agents can edit while it runs.

This file is for any agent working with the app. It covers how to **use** it, how to **change
its settings**, and how to **change the code**.

> **This will be a public project. Never commit real repo names, folder names, host names,
> tailnet names, paths under a home directory, or anything else about the owner's machines.**
> That covers code, comments, docs, examples, `repodash.json` and commit messages. Use placeholders
> (`my-app`, `myhost.example.ts.net`). Personal arrangement lives outside the repo, in
> `~/.local/share/repodash/` (layout, covers). Before committing, grep the diff for names from
> `ls ~/gitrepos`.

## Quick facts

| Thing | Where |
|---|---|
| Source | `~/gitrepos/repodash` (module `github.com/ezjones/repodash`, Go 1.26+, standard library only except Charm's Bubble Tea and Lip Gloss, used by the TUI (`internal/tui`) alone) |
| Run it | `./repodash` in a terminal opens the TUI (`w` there opens the web page, starting the server if needed); `./repodash -web` serves <http://127.0.0.1:8092>. Without a terminal, plain `./repodash` is the server |
| Settings file | `repodash.json` **in this repo**, next to the binary (created on first run as a near-empty file: only put what you change, because a list you set replaces the default list and would hide items added in later releases; tracked in git; an installed binary uses `~/.config/repodash/repodash.json` instead). Override with `-config FILE` or `$REPODASH_CONFIG` |
| Card positions, groups, kanban boards and columns | `~/.local/share/repodash/layout.json` (`$XDG_DATA_HOME` respected) |
| Images added in the UI | `~/.local/share/repodash/images/<repo>.<ext>` |
| TUI choices (`H` key hints, the `a` Appearance menu: theme, status dot, language, each repo's own colour; `seenVersion`, the last release whose What's new was shown; `inspectorMode` and `workRange`, the inspector's All tab; `panelWidth`, the inspector width dragged with the mouse) | `~/.local/share/repodash/tui.json` |
| Pinned repos (`p`; shared by the TUI and the page) | `~/.local/share/repodash/pins.json` |
| Hidden repos (`x`; shared by the TUI and the page; the repos stay scanned and untouched) | `~/.local/share/repodash/hidden.json` |
| Notes written in the info panel | `~/.local/share/repodash/notes/<repo>.md` (markdown; never inside the repo) |
| GitHub issues cache (TUI) | `~/.cache/repodash/issues.json` (`$XDG_CACHE_HOME` respected) |
| Update check cache | `~/.cache/repodash/update.json` (latest release tag and when it was asked; at most one request a day) |
| Agents' context sizes | `~/.cache/repodash/claude/<session_id>.json`, written by a Claude Code status line script (snippet in the README), read once a second, removed after 7 days |
| Log when started in the background | `~/.local/share/repodash/repodash.log` |
| Defaults, embedded in the binary | `internal/core/default-config.json` (`repodash -print-config` prints it) |
| Herdr desktop app view (a mod) | source `herdr-app/mods/repodash/` (embedded by `desktop.go`), installed to `<herdr home>/mods/repodash/` (`~/.config/herdr-app`; from WSL the Windows user's) with its `config.json` (bin, args, url, machine) and a stamp `.repodash-install.json`; where it went: `~/.local/share/repodash/desktop.json`; files replaced with `-force`: `~/.local/share/repodash/desktop-backup-<time>/` |

Flags: `-root DIR` (repos folder; default: the current folder if it holds git repos directly, except the home folder, else `~/gitrepos`; `DefaultRoot` in `internal/core/scan.go`), `-addr HOST:PORT` (default `127.0.0.1:8092`; use `:8092` to
reach it from other devices, only on a trusted network such as the tailnet), `-allow-host a,b`
(host names the page may be opened by, see Security notes), `-config FILE`, `-json` (scan once,
print JSON, exit), `-check` (validate settings, exit 1 on problems), `-print-config`, `-web` (web server; also implied by `-addr`, `-allow-host`, `-no-open` or no terminal), `-tui` (terminal UI, the default from a terminal), `-herdr-open` (the herdr plugin's open action), `-install-desktop` / `-uninstall-desktop` (the Herdr desktop app view; `-force` replaces changed files after copying them aside; `-root`, `-config`, `-addr` given with it are recorded for the server the view starts).

## Changing settings (the common job)

1. Edit `~/gitrepos/repodash/repodash.json` (the file in this repo). It is plain JSON. Every key is optional; delete a key and
   its default is used. Keys starting with `_` are ignored (use them for notes to yourself).
2. Run `repodash -check`. It prints each problem in words and exits 1 if there are any.
3. Done. The running server notices the change within about a second and every open browser
   updates without a reload. There is no restart and no build step for settings.

A mistake never breaks the page:

- A wrong type, an unknown word or an out-of-range number is reported and **that one setting**
  falls back to its default. The rest of the file still applies.
- A file that is not valid JSON (for example mid-edit) keeps the **last good settings** and
  reports the line and column. Fix the file and it applies.
- Problems show as a red dot on the gear button in the top bar, with the list inside, and in
  `curl -s localhost:8092/api/config | jq .warnings`.

### Settings reference

All keys, with their defaults. Lists replace the default list entirely.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `title` | string | `"RepoDash"` | Heading and browser tab title |
| `theme` | `auto` `light` `dark` | `auto` | `auto` follows the system |
| `scan.skip` | list of folder names | `[]` | Folders under the root to ignore |
| `scan.intervalSeconds` | 2-3600 | `15` | Rescan interval while a browser tab is open. Nothing is scanned when nobody is watching |
| `scan.staleDays` | 1-3650 | `30` | A clean repo with no commit for this long is "Quiet" |
| `defaults.view` | `auto` `grid` `canvas` `kanban` | `auto` | `auto` = canvas on wide screens, grid on phones |
| `defaults.kanbanMode` | `status` `board` | `board` | Kanban opens on your own boards, or on automatic columns by status |
| `defaults.sort` | `recent` `activity` `language` `alpha` | `recent` | Grid sort order. `recent` newest commit or edit first; `activity` most commits in the last 7 days first; `language` grouped by main language A-Z (no language last); `alpha` by name. Ties fall back to `recent`. Canvas *Arrange* and Kanban follow the same order |
| `defaults.reverse` | true/false | `false` | Reverse the sort |
| `defaults.filter` | `all` `bad` `warn` `ok` `stale` | `all` | Status filter on load |
| `defaults.remember` | true/false | `true` | Browsers remember their last view/sort. When `defaults.*` changes, the new defaults win once |
| `topbar.items` | list | see below | Which controls appear, in this order |
| `topbar.filters` | list of `bad` `warn` `ok` `stale` | all four | Which status buttons and kanban status columns, in this order |
| `labels.*` | strings | see file | Button text: `viewGrid` `viewCanvas` `viewKanban` `kanbanStatus` `kanbanBoard` `sortRecent` `sortActivity` `sortLanguage` `sortAlpha` `all` `remoteNo` `search` `addGroup` `arrange` |
| `statuses.<bad\|warn\|ok\|stale>.label` | string | Needs action / Loose ends / Clean / Quiet | Name shown on pills, buttons, columns |
| `statuses.<k>.color`, `.darkColor` | hex `#rgb` or `#rrggbb` | see file | Light and dark theme colour. Text on filled buttons is chosen for contrast automatically |
| `statuses.<k>.show` | true/false | `true` | Show or hide that status button in the top bar |
| `colors.accent`, `colors.accentDark` | hex | `#1c1e23` / `#e5e7ed` | Selected-button colour, light and dark |
| `card.cover` | true/false | `true` | Cover image/art on cards. If off, the status pill moves into the header |
| `card.coverHeight` | 40-300 | `98` | Cover height in px |
| `card.coverStyle` | `aurora` `deep` `gradient` `name` | `name` | Generated cover for repos with no image. `aurora` glowing colour on near-black, `deep` dark three-stop gradient with grain, `gradient` soft pastel blobs, `name` the repo name big on a flat colour (fixed size, long names are cut off). Drawn from the repo name, so a repo always gets the same art. Per repo: `repos.<name>.coverStyle`. The top bar can override this and the badge for one browser |
| `card.languageBadge` | true/false | `true` | Small badge in the cover's lower-right corner with the repo's main language (by tracked file count; hidden when none is recognised) |
| `card.branch` `note` `chips` `activity` `week` `worktrees` `agent` | true/false | `true` | Show or hide each card section |
| `updates.check` | true/false | `true` | Once a day, ask GitHub whether a newer release exists, and offer it in the TUI (`U`) and on the page. Off = no automatic request (pressing `U` or the page's Update still checks once). Applies live |
| `card.issues` | true/false | `true` | GitHub issues on the card (see Using the app). Needs the `gh` CLI, logged in. Off = `gh` is never run |
| `card.actions` | list of `image` `terminal` `copy` `info` | all four | Which buttons a card has. `terminal`, `copy` and `info` are header icons, in this order. `info` opens the README / Notes panel (a dot marks repos that have notes). `image` sits in the top-right corner of the cover (shown on hover; always visible on touch), or in the header if `card.cover` is off |
| `canvas.columns` | 1-12 | `4` | Columns when arranging cards |
| `canvas.cardWidth` | 200-600 | `280` | Card width in px (also kanban column width) |
| `canvas.gap` | 0-200 | `30` | Space between cards when arranging |
| `terminal.multiplexer` | `prefer-tmux` `prefer-herdr` `tmux` `herdr` | `prefer-tmux` | Which multiplexer the card's terminal button and "tab open" / agent badge use. The `prefer-` modes check both: an existing tab in the preferred one wins, then one in the other; with no tab, a new one opens in the preferred one if its server is running, else the other. `tmux` / `herdr` use only that one. Each browser can override it at the bottom of the gear (Settings) panel |
| `kanban.columns` | list of names | `["Todo","Doing","Done"]` | Columns a **new** board starts with. Each board then has its own columns, which you add, rename, move and delete in the page (they are saved in `layout.json`, not here). Repos with no column sit in Unsorted |
| `kanban.unsortedLabel` | string | `"Unsorted"` | Name of that first column |
| `covers.names` | list of file base names | logo, icon, cover, banner, hero, screenshot, preview, thumbnail, og, social | Cover candidates (`logo.png`, `logo-navbar.png`, ...) |
| `covers.dirs` | list of folders | assets, docs, public, static, images, img, .github, resources | Folders searched after the repo root |
| `covers.readme` | true/false | `true` | Use the first local image the README references |
| `repos.<name>.title` | string | folder name | Display name |
| `repos.<name>.note` | string | none | One-line note on the card |
| `repos.<name>.image` | path inside the repo | none | Cover for that repo, relative to the repo folder |
| `repos.<name>.hidden` | true/false | `false` | Leave the repo out of the scan entirely. For hiding repos you just do not want to see, `x` in the app is the per-user way (`hidden.json`, reversible, nothing else changes) |

`topbar.items` default: `title live view sort reverse kanbanMode filters remote hidden search agents spacer addGroup
arrange inspector appearance settings`. `inspector` toggles the side panel (see Using the app). `remote` is one *No remote* toggle (with a count; hidden when every repo has a remote) that combines with the status filter. `agents` is a live summary ("2 working · 1 waiting"). Allowed values are exactly those names plus `cover` and `theme`. Some only show in one view: `sort` and
`reverse` in Grid, `kanbanMode` in Kanban, `addGroup` and `arrange` in Canvas. `appearance` is a palette button that opens
a popover with the theme (auto, light, dark), the cover style (with previews) and the language-badge toggle. These save per
browser and override `theme`, `card.coverStyle` and `card.languageBadge` in the file until the browser's choice is cleared.
(`cover` and `theme` are the older separate controls: a cover-style select with a badge button, and a theme cycle button.)
On narrower windows the bar adapts by itself: sort buttons become a dropdown below 1640px, status buttons lose their
text below 1320px, view buttons below 1100px, and below 700px the status buttons become a dropdown, the search box shrinks to fit and Canvas is shown as the one-column Grid (your saved choice returns when the window widens).

The settings file is found next to the executable, so run the binary built in this folder (`go build`, then `./repodash`). `go run` builds into a temporary folder and would look for it there; use `-config` or `$REPODASH_CONFIG` in that case.

Cover order: image added in the UI, then `repos.<name>.image`, then a logo-like file in the repo
root, then the same names in `covers.dirs`, then the first README image (local files only, never
http), then generated art (`card.coverStyle`). Images over 4 MB and anything outside the repo are ignored.

### Recipes

```jsonc
// Rename a repo, add a note, hide another
"repos": {
  "my-app":     { "title": "My App", "note": "the web frontend" },
  "old-thing":  { "hidden": true }
}

// A simpler top bar: no search, no reverse, no gear
"topbar": { "items": ["title", "live", "view", "sort", "filters"] }

// Different kanban columns
"kanban": { "columns": ["Now", "Next", "Later"], "unsortedLabel": "Inbox" }

// Always open in Kanban, columns by status
"defaults": { "view": "kanban", "kanbanMode": "status" }

// Calmer card: just the cover, branch and status chips
"card": { "week": false, "activity": false, "worktrees": false, "actions": ["terminal"] }
```

(The file itself must be strict JSON: no comments, no trailing commas.)

## What the statuses mean

Computed in `internal/core/scan.go` (`classify`); only `scan.staleDays` is configurable.

- **Needs action** (`bad`): unpushed commits, a branch that was never pushed, or merge conflicts.
- **Loose ends** (`warn`): uncommitted files, commits behind upstream, or worktrees whose branch is already merged.
- **Clean** (`ok`): none of the above.
- **Quiet** (`stale`): clean, and the last commit is older than `scan.staleDays`.

A repo with no remote is not flagged (not everything needs one); the *No remote* top-bar toggle finds them.

"Behind" is only as fresh as each repo's last `git fetch`; RepoDash never fetches. "Edited" time
comes from the modification times of uncommitted files.

## Using the app

- **Views** (top bar): Grid (sortable list), Canvas (free arrangement), Kanban (columns).
- **Canvas**: drag a card by any part of it; drag the background or hold the **middle mouse
  button** anywhere to pan; scroll or pinch to zoom. **Right-click** empty canvas (long-press on
  touch) for *New group here*, *Arrange cards*, *Reset view*. A group frame moves the cards whose
  centre is inside it. Rename a group by double-clicking its title bar. Positions are saved in
  `layout.json`.
- **Kanban**: *Boards* (the default) are yours: tabs across the top switch boards, **+ Board** adds one, and
  clicking the active tab opens rename / move / delete. In a board, **+ Column** adds a column, double-click a
  title to rename it, the **⋯** button (or right-click the title) moves or deletes it, and you drag a repo card
  to any column. New boards start with the columns in `kanban.columns` (Todo, Doing, Done). Everything is saved
  in `layout.json` under `boards` and `activeBoard`. *By status* is the automatic read-only alternative.
- **Agent state**: a card's small icon shows the agent in that repo's tmux/herdr pane: spinning ring = working, pulsing red dot = waiting for you, green dot = idle (hover for the words). Canvas group frames show their worst member; the tab title shows totals. Next to the icon, the agent's context size (`82k`; yellow from 70% of the window, red from 90%; the inspector says `82k of 1M (8%)`), from the JSON Claude Code gives its status line, which a status line snippet saves per session (`internal/core/context.go`; JSON fields `context` and `context_size`, also in the `agents` event). Shown only while that repo has an agent; the newest session inside the repo folder wins. It is fed by a separate 1-second poll of the multiplexers (`pollAgents` in `internal/server/hub.go`, SSE event `agents`), so it follows the agent within about a second without the slow git scan. Hidden by `card.agent: false`.
- **GitHub issues** (`internal/core/issues.go` fetches, `internal/server/issues.go` feeds the page): for a repo whose `origin` is on github.com, the card shows **Done** (the most recently closed issue, with how long ago) and **Next** (the oldest open issue, lowest number); each links to the issue on GitHub in a new tab. Pull requests are not counted. Repos with no issues show nothing. The data comes from the `gh` CLI (its own login; RepoDash stores no token) every 5 minutes while a browser tab is open, as a separate feed (SSE event `issues`) so the git scan stays fast. If `gh` is missing or logged out, the gear button shows a red dot with the reason. Read-only: it never creates or edits issues. Turn it off with `card.issues: false`.
- **Terminal UI** (`repodash -tui`, no web server): the same cards in a terminal, always dark, adapting to narrow screens (1 column at ~40 cols). `i` shows or hides the inspector (commits, issues, notes): beside the cards from 76 cols, full screen below that; it starts hidden. Keys: hjkl/arrows move, g/G, ctrl-d/u, `/` search, `s`/`S` sort and reverse (recent, activity, language, alpha, issues), `x` hides or unhides the selected repo (selection moves to the next card; saved in `hidden.json`, shared with the page; nothing in the repo or its layout changes, hidden repos are still scanned), `X` shows only the hidden repos (a hidden-only view for this session: `x` unhides, `X` or Esc goes back; the footer says "N hidden" / "showing N hidden"), `p` pins or unpins the selected repo (pinned repos come first in every sort and direction, marked `📌` before the name; saved in `pins.json`, which the web page shares), `f`/`F` status filter, `r` rescan, `n` opens a notes dialog (a box over the grid, full screen below 60 cols; `internal/tui/dialog.go`): view with j/k/PgUp/PgDn/wheel, `e` or Enter edits in a `bubbles/textarea` (Ctrl+S saves, Esc asks "Save changes? y/n" when changed), `o` opens `$VISUAL`/`$EDITOR` (else nano or vi), no notes opens straight in edit mode; `e` on the grid edits in `$EDITOR` directly (the inspector shows all notes, or an "n: add notes" hint), `t` the inspector's All tab (see This repo / All below), `L` lazygit in the selected repo (inside herdr a popup, the plugin's `lazygit` pane, opened by `core.HerdrPopup`; if that fails, or outside herdr, `tea.ExecProcess` hands it the screen; quitting returns to the cards, then a rescan), `U` update to the newer release offered at the bottom right (a yellow chip left of the running version, which the footer always shows when it fits) (checks once a day; downloads, verifies, replaces the binary and restarts; says why when it cannot, see `UpdateBlocker`), `w` web page (starts a detached `repodash -web` with the same `-root`/`-addr`/`-config` if nothing answers, logging to `repodash.log`), `i` inspector (click a commit to expand it, an issue to open it in the browser; keyboard: Tab moves the keys into it, opening it if hidden, then j/k/arrows and g/G move over those lines, Enter or `o` acts, Tab/Esc/h back to the cards, footer shows INSPECTOR; a click in the panel focuses it, a click on a card returns; `J`/`K`/`o` work from the cards too), `a` (or a click on ◐ in the top bar) opens the Appearance menu (`internal/tui/appearance.go`): theme (`colourful` the default, `plain`, `soft`, `ink` no band and a coloured name, `status` band coloured by status), status as words or a dot, language badge on or off, and a colour of the selected repo's own (six swatches; it wins over the theme); j/k rows, h/l change, mouse clicks on every control, a click on a card behind it selects that card and keeps the menu open; changes apply at once and are saved in `tui.json`. TUI only: the web page does not read these. `H` hides or shows the footer's key hints (remembered in `tui.json`; while hidden the row only appears for prompts, messages and an update offer), `?` help, `q`/Esc close. Enter jumps to the repo's workspace (asks "Create a workspace for X? y/n" if none; `c` creates without asking). The agent state is a dark chip in the card band: a yellow braille spinner (animated by a 120 ms tick that runs only while a visible repo is busy), a red dot for waiting, a green dot for idle, then the context size (kept over the status words when the band is short of room). Mouse: click selects, double-click jumps, wheel scrolls. Inside herdr, Enter always uses herdr and the TUI keeps running; outside herdr it follows `terminal.multiplexer`. Also runs inside herdr via the plugin (`herdr-plugin.toml`): the `open` action (`repodash -herdr-open`) focuses the tab whose title is `RepoDash`, or opens the TUI in a new tab. Not a popup: herdr popups take all input until they close.
- **Web keys** (same as the TUI, in Grid, Canvas and Kanban; ignored while typing or with a dialog open): `h j k l`/arrows move the selection to the nearest card on screen (it is the inspector's selection), `g`/`G` first/last, `ctrl-d`/`ctrl-u` half a screen, Enter or `c` jump to the repo's terminal, `n` opens the README and notes panel, `x` hides or unhides the selected repo and `X` (or the top bar's quiet "N hidden" button, item `hidden`, shown only when something is hidden) switches to a hidden-only view (hidden repos leave Grid, Canvas, Kanban and the status counts and keep their canvas position and kanban column; the view is never remembered, a reload opens the normal one). It always lays the hidden repos out as the Grid, whatever the saved view, under a sticky yellow strip "Hidden repos (N) · x unhides · X or Esc goes back" with a × button; `x` (or the inspector's Unhide) unhides the selected repo and moves on, unhiding the last one returns to normal, and leaving restores the saved view and the earlier selection. The agent summary and the All tab still include hidden repos, `p` pins or unpins the selected repo (pinned repos come first in Grid, Kanban columns and Canvas *Arrange*, whatever the sort; a pin icon before the name, click it to unpin), `/` search (Enter keeps, Esc clears), `s`/`S` sort and reverse, `f`/`F` status filter, `r` rescan, `i` inspector, `t` inspector on All / back to This repo, `1`/`2` inspector tabs, `d`/`D`/`w`/`m` All's range, `U` update (when the top bar offers `↑ vX.Y.Z`), `?` help. With the inspector open, click a commit to expand it (author, date, body, files, GitHub link) or an issue to open it; `J`/`K` move over those rows, `o` or Enter acts.
- **Inspector** (top-bar panel icon, or the `i` key): a 360px panel docked on the right (full screen below 700px) with the clicked card's details: status, branch, agent, workspace, recent commits, issues, worktrees and the first lines of its notes. Commits expand, issues open on GitHub, and a worktree line jumps to a terminal in that worktree's folder (an existing tab there, else a new one; the TUI asks first, as Enter does); `J`/`K` move between these lines and `o` activates one. A plain click on a card selects it (in Canvas a drag still moves it); it starts hidden and each browser remembers open or closed. Drag its left edge to resize it (260px up to 70% of the window, saved per browser as `inspW`; double-click resets); in the TUI drag the `│` line (saved as `panelWidth` in `tui.json`; it still goes full screen below 76 cols).
- **Info panel** (ⓘ icon): one panel, no tabs. The repo's `README.md` is on top (read-only, rendered as markdown, 256 KB cap, collapsible, and the divider between the two can be dragged; the split is remembered per browser). Your own **Notes** are underneath, ready to type in. Notes are markdown, Obsidian-style: every block shows rendered, click one to edit its raw markdown, click away to render it. A small toolbar inserts bold, italic, code, heading, list, task and link, Enter continues a list, and `- [ ] ` tasks tick with a click. Notes autosave to the notes folder.
- **This repo / All** (inspector tabs; internally the modes are `repo` and `today`; `internal/core/work.go`: `WorkBounds`, `Work`, `WorkMarkdown`): the inspector has two tabs, **This repo** (the selected card, as above) and **All**: work across all repos (not filtered) in a range, `today` (since midnight), `yesterday`, `week` (the last seven days including today) or `month` (the last 30). Per repo, most recent first: its commits on any local branch (`git log --branches --since`, so worktree branches count; at most 50) and its uncommitted files when they were edited inside the range. `t` opens the inspector on All (in the TUI also focusing it), or flips between the tabs; `1`/`2` pick This repo / All while the inspector shows; in All `d`/`D`/`w`/`m` pick today / yesterday / week / month (TUI: with the inspector focused, since `w` on the cards is the web page; page: whenever it is open); moving onto a line selects that repo's card without leaving Today; `o`/Enter jumps to its terminal. TUI: `[`/`]` change the range, `y` copies the list as markdown (OSC 52), the tab and range are saved in `tui.json`, the work is recomputed after a scan at most every 15 s (`internal/tui/tui_work.go`). Page: a range control and *Copy as markdown*, tab and range per browser (`inspMode`, `workRange`), refetched on `repos` events at most every 15 s; it reads `GET /api/work`.
- **What's new** (`internal/core/changelog.go` parses `CHANGELOG.md`, which `changelog.go` at the root embeds): a centred box listing the running release's changelog section, then every earlier one. It opens by itself on the first start of a new release (TUI: `seenVersion` in `tui.json`; page: `repodash.seenVersion` in each browser's localStorage; `core.NewsDue`): a fresh install with no saved choices stays quiet, dev builds never open it. Clicking the version reopens it (TUI footer, bottom right; page top bar, after the live dot). Esc or Enter closes it; j/k scroll in the TUI. The page reads `GET /api/changelog`. Write `CHANGELOG.md` for users: this is where they read it.
- **Card icons**: picture icon sets a cover (or drop an image file on the card); terminal icon
  jumps to that repo's tmux tab or herdr workspace, or opens one; copy icon copies `cd <path>`.
- **Gear button**: shows the settings file path and any problems with it, and a per-browser choice of tmux or herdr for the terminal button.

## HTTP API

Handy for scripts and tests. All local; see the security notes before exposing the port.

| Route | Purpose |
|---|---|
| `GET /api/repos` | Latest scan as JSON (same as `repodash -json`) |
| `GET /api/config` | `{config, warnings, path}`: merged, validated settings |
| `POST /api/refresh` | Rescan now |
| `GET /events` | Server-sent events: `config` and `repos` (each is the full JSON) |
| `GET /api/layout`, `PUT /api/layout` | Canvas/kanban state. PUT needs `Content-Type: application/json` |
| `POST /api/open` | `{"name": "<repo>", "worktree": "<path>"}`: select or open that repo's tmux window. With `worktree` (the `path` of one of the repo's `worktrees` in `/api/repos`) it opens that folder instead; any other path is refused with 404 |
| `GET /api/info/<repo>` | `{readme, readme_name, notes}` for the info panel |
| `GET /api/work?range=today\|yesterday\|week\|month` | `{range, from, to, repos: [{name, commits: [{hash, at, subject}], uncommitted, edited, last}], markdown}`: the inspector's All tab (default `today`; unknown range 400). Cached 10 s per range |
| `GET /api/changelog` | `{version, releases: [{tag, items}]}`: `CHANGELOG.md` as embedded in the running binary, newest first, empty sections left out (What's new) |
| `GET /api/update` | `{version, latest, blocker, restart?}`: running version, newer release tag if known (else empty), why it cannot self-update (else empty); `restart: "failed"` after a failed restart. Also pushed as SSE event `update` |
| `POST /api/update` | Update the binary the server runs to `latest` and restart in place. JSON content type; **loopback only**: the client address and the `Host` name must both be this machine, so a local reverse proxy (`tailscale serve`) cannot pass it on (403 otherwise); 409 when blocked, up to date or already running; 502 on a failed download; 200 `{updated: tag}` then restarts after ~300 ms |
| `GET /api/commits/<repo>` | `{commits: [{hash, at, subject}], web?}`: the 5 newest commits, for the inspector |
| `PUT /api/hidden/<repo>` | Hide or unhide: JSON `{"hidden": true\|false}`; saved in `hidden.json` (204); `/api/repos` (`hidden`) and every open tab have it at once, without a rescan |
| `PUT /api/pins/<repo>` | Pin or unpin: JSON `{"pinned": true\|false}`; saved in `pins.json`; `/api/repos` (`pinned`) and every open tab have it at once, without a rescan |
| `PUT /api/notes/<repo>` | Save notes: JSON `{"text": "..."}` (empty text deletes the file; max 256 KB) |
| `GET /img/<repo>` | The repo's cover image |
| `PUT /api/image/<repo>`, `DELETE /api/image/<repo>` | Set (body = image bytes, `Content-Type: image/*`, max 4 MB) or remove a custom cover |

## Code map

Three packages under `internal/`, plus `main.go` at the root. `tui` and `server` import only `core`; `core` and `server` never import Charm.

| Package | Job |
|---|---|
| `main.go` | Flags, `settingsPath`, mode choice (`-check`, `-json`, `-print-config`, `-version`, `-herdr-open`, TUI, web) |
| `internal/core` | Everything that is not a screen: settings, scanning, notes, covers, issues, terminal jumping |
| `internal/server` | The web dashboard: routes, the hub that rescans and pushes SSE, the layout store, the page |
| `internal/tui` | The terminal UI (Bubble Tea) |

| File | Job |
|---|---|
| `internal/core/config.go` | Loads, merges, validates and live-reloads `repodash.json`; global `cfg` (`Config`, `LoadConfig`, `SetConfig`) |
| `internal/core/default-config.json` | Every setting and its default; embedded with `go:embed` |
| `internal/core/scan.go` | Runs git per repo (`git status --porcelain=v2`, `log`, `worktree`...), reads tmux panes, classifies status |
| `internal/core/context.go` | Agents' context sizes from the status line feed (`ClaudeContexts`, `ContextFor`) |
| `internal/core/changelog.go` | `CHANGELOG.md` parsed into releases (`Changelog`), `NewsDue` (whether What's new opens on start) |
| `internal/core/work.go` | Work across repos in a time range, for the inspector's All tab |
| `internal/tui/tui_work.go` | The TUI inspector's All tab |
| `internal/server/work.go` | `GET /api/work`, with a short cache |
| `internal/tui/news.go` | The TUI's What's new box |
| `internal/core/language.go` | Main language of a repo |
| `internal/core/commits.go` | Recent commits and one commit's detail |
| `internal/core/hidden.go` | Hidden repos (`hidden.json`): `ReadHidden`, `SetHidden` |
| `internal/core/pins.go` | Pinned repos (`pins.json`): `ReadPins`, `SetPinned` |
| `internal/core/notes.go` | README reading and notes storage behind the info panel |
| `internal/core/image.go` | Cover discovery and custom image storage |
| `internal/core/tuiprefs.go` | The TUI's remembered choices (`tui.json`) |
| `internal/tui/appearance.go` | The TUI's Appearance menu, themes and per-repo colours (`bandFor`) |
| `internal/core/issues.go` | GitHub issues: `gh api` per github.com repo, cache |
| `internal/core/tmux.go` | "Open in tmux", and `OpenInTerminal` which picks tmux or herdr |
| `internal/core/herdr.go` | Same for herdr, through its CLI (`herdr pane list`, `workspace focus`, `tab focus`, `workspace create`) |
| `internal/core/jump.go` | Shared jump/create logic for tmux and herdr (used by the TUI) |
| `internal/core/open.go` | Opens the default browser |
| `internal/core/update.go` | Self-update: daily release check (`CheckUpdate`), `UpdateBlocker`, `ApplyUpdate` (checksum, `-version` test, rename), `Restart` (`update_unix.go`). `REPODASH_UPDATE_URL` points it at a test server |
| `internal/server/server.go` | `Serve`: routes, listening, host check, layout store |
| `internal/server/hub.go` | The hub: rescans, polls agents, pushes SSE |
| `internal/server/issues.go` | The slow issues feed (SSE event `issues`) |
| `internal/server/update.go` | Self-update: daily release check (SSE event `update`), `GET`/`POST /api/update` |
| `internal/server/notes.go`, `image.go` | HTTP handlers for the info panel, notes, commits and covers |
| `internal/server/openweb.go` | The TUI's `w` key: find or start the web server, open the browser |
| `internal/server/web/index.html` | The entire UI (HTML, CSS, vanilla JS), embedded with `go:embed`. No framework, no build step |
| `internal/tui/tui*.go` | The terminal UI: model and keys, data, view, colours |
| `desktop.go`, `internal/core/desktop.go` | The Herdr desktop app view: embeds `herdr-app/mods/repodash`; `DesktopHome` (finds the app's folder, WSL included), `InstallDesktop` / `UninstallDesktop` (stamp of file hashes: never replaces a changed file without `-force`, which backs it up), `RefreshDesktop` (on `-web` start, brings an untouched install up to this release) |
| `herdr-app/` | The mod itself (`mods/repodash/`: `main.js` cards, top bar, keys, dialogs; `inspector.js`; `art.js` cover art ported from the page; `util.js`), plus `RECIPE.md`, `preview.png` and `keys.json` for herdr.dev. Its `⋯` menu adds a sidebar tile by copying a layout (`layout.clone`, then `layout.set` on that copy only: `repodash`, or `<layout>-repodash`); it never edits a layout it did not just copy. Check it with `herdr-app check <its folder>`; it reads the same HTTP API as the page |
| `herdr-plugin.toml` | herdr plugin manifest: action `open` running `./repodash -herdr-open`, tab pane `grid` running `./repodash -tui`, popup pane `lazygit` (the TUI's `L`); `scripts/herdr-build.sh` builds the binary into the plugin root |

## Changing the code

Build: `CGO_ENABLED=0 go build -o repodash .` Then `gofmt -l .` and `go vet ./...` must print nothing.
`internal/server/web/` is embedded, so **any change to `index.html` needs a rebuild and a restart** to show up.
Check the page script parses: `node -e "const s=require('fs').readFileSync('internal/server/web/index.html','utf8'); new Function(s.match(/<script>([\s\S]*)<\/script>/)[1])"`.

**Adding a setting** (do all five or it will drift):

1. Add the key with its default to `internal/core/default-config.json`.
2. If it has a restricted set of values or a range, validate it in `validate()` in `internal/core/config.go`.
   Unknown keys and wrong types are already rejected by `merge()`.
3. If the Go side needs it, read it in `ParseSettings()` into the `Settings` struct in `internal/core/config.go`.
4. Use it in `internal/server/web/index.html` through `C('path.to.key', fallback)`. Settings reach the page as one
   merged object; `applyConfig()` re-renders everything when they change.
5. Add a row to the reference table above.

**Changing a default list** (`topbar.items`, `card.actions`): older releases wrote a full copy of the defaults into users' settings files, and a list in the file replaces the default. Add the OLD list to `retiredLists` in `internal/core/config.go`, so files that never edited it pick up the new default. `go test ./...` checks this.

Conventions: standard library only for the server (the TUI, `internal/tui`, alone uses Charm's Bubble Tea and Lip Gloss), `CGO_ENABLED=0`, no JS dependencies. Git is always run with
`GIT_OPTIONAL_LOCKS=0` so a scan never blocks someone's `git commit`. The app is read-only toward
the repos: it never fetches, checks out, or writes inside a repo.

### Restarting the real instance

```sh
# find it by its exact command line; never use `pkill -f`: the pattern also matches your own shell
for p in $(pgrep -x repodash); do [ "$(tr '\0' ' ' </proc/$p/cmdline)" = "./repodash -web " ] && kill $p; done
cd ~/gitrepos/repodash && (nohup ./repodash -web > ~/.local/share/repodash/repodash.log 2>&1 &)
```

### Testing without disturbing the real one

The real instance's `layout.json` is the user's hand-arranged work. **Do not drag, group or
assign cards in a browser pointed at the real port.** Use a scratch instance:

```sh
S=$(mktemp -d)
XDG_DATA_HOME=$S ./repodash -web -addr 127.0.0.1:8097 -config $S/repodash.json &   # own layout, images and settings
```

then drive `http://127.0.0.1:8097` (Playwright works well; a pty-attached `tmux` client works for
the tmux button). To test "Open in tmux" use a throwaway tmux server (`env -u TMUX TMUX_TMPDIR=$S/tmux tmux
new-session -d ...` and start that instance with the same `TMUX_TMPDIR`) so no real tab moves.
**Always prefix `env -u TMUX`**: inside a tmux pane `$TMUX` wins over `TMUX_TMPDIR`, so a plain
`tmux` command would hit your real server. Never run `tmux kill-server` here; end the demo with
`tmux kill-session -t <name>` using the same prefix.

Useful checks: `repodash -check -config FILE`; `curl -s localhost:8097/api/config | jq .warnings`;
break the settings file on purpose (invalid JSON, a bad enum) and confirm the page keeps working.

## Security notes

- The default bind is `127.0.0.1`. The API has no login; anyone who can reach the port can read
  repo names/status and open tmux windows. Expose it (`-addr :8092`) only on a trusted network.
- **Host check (DNS rebinding).** A hostile web page can make a browser resolve its own name to
  127.0.0.1 and then call this server as if same-origin. So requests are refused (403) unless the
  `Host` header is `localhost`, an IP address, the host part of `-addr`, or listed in
  `-allow-host`. Opening it by a name, for example a Tailscale name, therefore needs
  `./repodash -addr :8092 -allow-host myhost,myhost.example.ts.net`. Write requests that carry an
  `Origin` header must also match `Host`.
- Git is run with `core.fsmonitor=false`: a repo's own `.git/config` can name programs git runs on
  `git status`, and not every folder under the root is a repo we created.
- State-changing routes require a JSON or `image/*` content type. A web page on another origin
  cannot send those without a CORS preflight, which the server never answers.
- **Self-update** downloads only from the project's GitHub releases (redirects followed, never https to http), installs only a file whose SHA-256 matches the release's `checksums.txt` and that answers `-version` with the expected tag, writes it beside the binary and renames it over (never half-written). `POST /api/update` needs a loopback client *and* a loopback `Host`. A cover upload landing in the ~300 ms before the restart could be cut short (covers are written in place).
- Repo names are validated (`validRepo`): a plain folder under the root containing `.git`. Cover
  paths are resolved through symlinks and must stay inside the repo.

## Not built yet

A command-line table (`repodash -json` is the data source for it), authentication, ordering of
cards within a kanban column, generated thumbnails (covers load at full size, capped at 4 MB),
and a real-device check of touch long-press on iOS.

## Releases and install

- Before tagging, rename `## Unreleased` in `CHANGELOG.md` to `## vX.Y.Z` (and start a new empty `## Unreleased`): the workflow publishes that section as the release text on GitHub, falling back to generated notes when there is none. Write it for users. Bump `version` in `herdr-plugin.toml` too.
- `git tag vX.Y.Z && git push --tags` triggers `.github/workflows/release.yml`: it builds linux/darwin x amd64/arm64 (`CGO_ENABLED=0`, version via `-X main.buildVersion`), and publishes tarballs, `checksums.txt` and `install.sh` as release assets.
- `install.sh` (repo root) is what `curl ... | sh` runs. Test it offline with `BASE_URL=file:///dir PREFIX=/tmp/bin sh install.sh` against a dir holding the tarball and `checksums.txt`.
- On start RepoDash opens the page in the default browser (`internal/core/open.go`: `open` on macOS, `wslview`/`cmd.exe` on WSL, `xdg-open` elsewhere), only when stdout is a terminal. `-no-open` disables it.
