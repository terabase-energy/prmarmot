<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/branding/logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/branding/logo-light.svg">
  <img src="assets/branding/logo-light.svg" alt="PR Marmot — the marmot standing watch" width="320" height="100">
</picture>

# PR Marmot

**40 open pull requests. Which one needs you?** Thought they were all green? One
is approved but blocked by failing CI and two unresolved comments. PR Marmot is a
desktop dashboard for GitHub pull requests, for macOS and Linux: the open ones
that involve you, across your repositories, with a plain-language **Note** on
each saying where it stands, kept there until that changes. You act on GitHub;
PR Marmot never changes anything there. Free and open source (MIT).

Built for leads, maintainers, and anyone whose coding agents open pull requests
for them.

Your GitHub token stays on your machine (in the keychain on macOS), with no PR
Marmot account, no server and no telemetry. The app talks only to GitHub, and
every line of it is here to read.

![PR Marmot's board: the Approved section, then Needs action opening with #1842, approved but blocked by failing CI and two unresolved comments; each pull request has a Note such as "CI failing", "merge conflict — rebase" or "assign alex + sam"](assets/screenshots/board.png)

*Involving me, across all repositories. Every repository, person and pull
request shown is fictional.*

## Get it

```sh
brew install --cask oliver-kriska/tap/prmarmot
```

Or, without Homebrew:

```sh
curl -fsSL https://raw.githubusercontent.com/oliver-kriska/prmarmot/main/install.sh | sh
```

Signed and notarized for Apple-silicon Macs. Linux and Intel Macs build from
source; see [Install](#install).

## Three views

- **Involving me** — open PRs you opened, are assigned to, commented on or were
  mentioned in, across your repositories, sorted by what they need (**My PRs**
  for one repository).
- **Review queue** — what was requested from you, and what nobody was asked to
  review yet and is free to pick up.
- **All open** — every open PR in one repository, whoever opened it, in the same
  sections.

For scripts and coding agents, `prmarmot-cli` prints the same views as a table,
Markdown or JSON (schema in [`cli/schema/`](cli/schema/)), `watch` streams one
event per line, and `watch --pr OWNER/NAME#N --until ci-pass` blocks until the
condition is met (`prmarmot-cli skill install` teaches your agent to use it).
See [Terminal and agent CLI](#terminal-and-agent-cli).

**PR Marmot for iPad** is coming to the App Store: free for seven days, then
bought once, with no subscription. Get notified:
[github.com/oliver-kriska/prmarmot/discussions/8](https://github.com/oliver-kriska/prmarmot/discussions/8)

## What it does

**A native desktop dashboard for deciding what to do next on GitHub pull
requests.** PR Marmot turns CI, review requests, completed reviews, unresolved
comments, conflicts, labels, linked issues, and GitHub stacks into focused
views with a plain-language **Note** on every row.

- **Involving me** is the zero-config, all-repositories default. Your own PRs
  keep actionable Notes; other authors' PRs use ownership-aware status Notes:
  a teammate's PR with open threads nobody answered you on waits on its
  author, and the author's reply or 👍 on your latest comment makes it your
  turn. Only your own drafts are listed; someone else's draft appears once it
  is marked ready.
  Selecting one repository changes this queue to **My PRs** with the existing
  authored behavior.
- **Review queue** separates PRs that request your review from PRs with no
  reviewer requested that are available for someone to pick up.
- **All open** lists every open PR in one repository, whoever opened it, in
  the same sections as the other views. A label or author filter goes to
  GitHub's search, so it covers the whole repository, not just the PRs loaded
  so far.
- **One name per section, in your order:** a section is called the same in
  every view, and Settings → **Section order** puts them in the order your
  workflow needs. The header counts only what needs you in the view on screen.
- **Read-only by design:** PR Marmot can open a PR or linked issue and copy its
  URL, but it never assigns reviewers, comments, merges, or changes GitHub.
- **Signs in with your GitHub account:** it uses your
  [GitHub CLI](https://cli.github.com) login when you have one, and otherwise
  asks you to sign in with a one-time code or a token.

![My PRs view showing authored pull requests grouped by next action](assets/screenshots/my-prs.png)

*My PRs. All repositories, people, pull requests, labels, and statuses shown in
the screenshot are fictional.*

![Review queue showing requested and available reviews](assets/screenshots/review-queue.png)

*Review queue. The screenshot uses entirely fictional data. “Requested” means
your user was explicitly requested. “Available to review” means the PR has no
pending user or team review request; it is an optional pool, not an assignment.*

Native GitHub stacks are grouped and ordered by layer, so dependent PRs can be
reviewed from the base upward. PRs without native stack metadata also form a
**Branch tree** when one targets another loaded PR's head branch in the same
repository, drawn with the same layer markers in parent-first order; Details
names each PR's parent. A dependency on a native-stack layer appears as
**Based on #N**, without adding a layer to GitHub's stack. A label such as `backend`, `security`, or
`frontend` supplies context at scan speed. Together, stack order and labels make
the available pool useful when choosing work that matches your area without
pretending GitHub assigned it to you.

## Install

### Requirements

None beyond the app itself. If you use the
[GitHub CLI](https://cli.github.com), PR Marmot uses its login and there is
nothing to set up:

```sh
gh auth login
```

Otherwise the sign-in screen appears when the window opens, offering **Sign in
with GitHub** (a one-time code you type at github.com), **Use a token**, and
**Enterprise host**. See [Signing in](#signing-in).

Prebuilt releases are signed and notarized for **Apple-silicon macOS**. Linux
and Intel Mac users build from source for now.

### Apple-silicon macOS

Run the installer from inside a GitHub checkout so it can detect that
repository, or pass the initial repository explicitly:

```sh
# Detect the repository from the current checkout
curl -fsSL https://raw.githubusercontent.com/oliver-kriska/prmarmot/main/install.sh | sh

# Or configure a repository explicitly (recommended for scripted installs)
curl -fsSL https://raw.githubusercontent.com/oliver-kriska/prmarmot/main/install.sh \
  | sh -s -- --repo owner/name
```

The installer downloads the latest macOS arm64 release, installs
`/Applications/prmarmot.app` (`~/Applications` for accounts that cannot write
`/Applications`; `--dir <dir>` to choose), verifies the published checksum,
Developer ID signature, notarization ticket, Gatekeeper acceptance, and that the
app is signed by PR Marmot's own Apple team (Gatekeeper accepts any notarized
developer), and creates the config file only when it can resolve an accessible
repository. It never overwrites an existing config, and it moves the installed
app aside rather than deleting it, so a failed install leaves the previous
version in place. It also links the bundled
[terminal and agent CLI](#terminal-and-agent-cli) as `~/.local/bin/prmarmot-cli`
(`--bin-dir <dir>` to choose another directory, `--bin-dir ""` to skip).

Or install the same signed artifact with Homebrew:

```sh
brew install --cask oliver-kriska/tap/prmarmot
```

The cask links `prmarmot-cli` into Homebrew's `bin` as well.

Every install path — the installer, Homebrew, and `make install` — uses the same
`/Applications/prmarmot.app`, so a Mac has one PR Marmot. The installer and
`make install` remove an older copy that earlier versions put in
`~/Applications`. Once Homebrew manages the app, update with
`brew upgrade --cask prmarmot`; the installer refuses and says so. If an app is
already in `/Applications` when you first install the cask, use
`brew install --cask --force oliver-kriska/tap/prmarmot` to replace it.

**Updating? Quit the installed app before running the installer again.**

The former app was named `prboard`. PR Marmot uses new app, binary, config, and
state names. Keep the old installation and data until the first PR Marmot
launch confirms the app's one-time storage migration; see
[`packaging/RELEASING.md`](packaging/RELEASING.md).

The **Unresolved** column shows open review-thread counts in every board view
(`0` when none; `+` when GitHub's thread window makes the count a lower bound).
On PRs you authored, unresolved threads keep the PR in **Needs action**, even
if you have replied or the PR is a draft. Resolving the threads removes that
blocker; any remaining blockers still apply.

The **Unanswered** column counts unresolved review threads awaiting an answer
from the PR author. An author reply or the author's 👍 reaction on the latest
comment from someone else answers a thread; a reviewer follow-up makes it
unanswered again. Other people's reactions do not count. It shows `0` when
all open threads are answered, `+` for a lower bound, and `—` when answer data
is unavailable (including when the author's reaction could fall outside the
latest 100 thumbs-up reactions).
It appears automatically when space allows; right-click any column header to
show it at other widths. Its visibility and order are saved with the other
columns.

The **Lines** column shows lines added (`+`, green) and removed (`−`, red),
with the changed files on hover. It shows by default on wide windows (1360px
and up); right-click any column header to show or hide it at other widths.

The **Repository owner** and **Repository name** columns show the two parts of
`owner/name` separately. Both are hidden by default; right-click any column
header to enable them. Column visibility is saved between launches.

The **Ticket** column links each PR to its Linear issue. The app reads the
issue from the comment Linear's GitHub integration posts on the PR (any
`linear` or `linear-code` comment marked `<!-- linear-linkback -->`, among
the first ten), then falls back to an `[issue_link]` match in the title or
branch name. A ticket found is cached and not fetched again; a PR with no
Linear comment yet is checked again after 30 minutes. To re-read one,
right-click its row → **Refresh Linear ticket** (or a selection → **Refresh
Linear tickets**).

Drag a column header to reorder the columns: the order holds in every view
and window width, and is saved as `column_order` in config.toml.

### Repository coverage

Open **Repos** to choose which repositories the board fetches. **Sync** refreshes
the repository list; the last successful list is saved between launches.
Choose **Include** to fetch only checked repositories, or **Exclude** to omit
checked repositories, then click **Apply**. An empty Include list shows an empty
board; an empty Exclude list keeps the default coverage of all repositories.
**Exclude archived repositories** overrides either selection mode, including
explicitly included repositories. It applies to every board search and Load more.
The selection narrows GitHub searches, including Load more, and skips watched
or snoozed PR refreshes in omitted repositories.

### Refresh and cache settings

Settings controls the foreground refresh interval (default 300 seconds),
background interval (900 seconds), and thread follow-up interval (600 seconds).
An inactive window polls no faster than the background interval or the foreground
interval, whichever is longer. Returning to the app refreshes a stale board
within five seconds. Manual board refresh remains immediate, subject to the
existing rate-limit and in-flight guards.

Thread follow-ups reuse cached results until their interval expires, even during
manual board refreshes. Uncached PRs fetch their thread details on the next board
refresh; cached replies update on the next board refresh after their TTL expires. This cache is separated by GitHub host and
account, bounded to 512 PRs and 8 MiB, and never reuses rate-limit counters.

**Cache location** accepts an absolute directory for board and thread cache files.
Blank keeps the existing default state directory. Changes apply to subsequent
cache operations; existing files are not moved or deleted. Credentials, watches,
snoozes, and attention history remain in their original locations. An unavailable
cache directory causes requests to proceed without persistent cache savings.

### Open a PR in VS Code

In Settings → Advanced, set **Repositories folders**: one or more absolute folders
separated by `;`, or add them with **Add folders…**. Click the **VS Code icon**
beside the binoculars in a PR row, or select a PR and click **Open in VS Code** in
its details toolbar.

PR Marmot searches the folders recursively, in the order listed, for the first
repository whose remote matches the PR, then reuses an existing worktree tracking
its head branch. A folder inside an earlier one is searched once, and a missing
folder (an unplugged drive, say) is skipped while any other can be opened.
Repository and PR checkout locations are cached across launches and checked before
reuse; a cached repository is kept while it is inside one of the folders, so
reordering or adding folders does not move a PR to a different clone.

When a checkout is needed, creation follows `wt.sh` conventions:
`<repo-root>.worktrees/<slugified-branch>`. Slugs are lowercase, replace runs of
characters outside `a-z0-9._-` with a hyphen, collapse repeated hyphens, and trim
leading/trailing hyphens. The new branch starts at the fetched PR head, including
fork PRs. An existing branch without a matching worktree, or an occupied destination,
is reported as a collision; nothing is overwritten. Existing checkouts are opened
without pulling, resetting, or discarding local edits.

Git uses your existing credentials. VS Code opens in a new window via `code -n`,
with macOS application discovery as a fallback. The setting can also be written in
the configuration file as `repositories_dir = "/absolute/path/to/projects"` for one
folder, or `repositories_dirs = ["/path/to/work", "/path/to/oss"]` for several
(`repositories_dirs` wins when both are set; Settings keeps `repositories_dir` on the
first folder so older builds still find it).

### Start a review in VS Code Agents

Set **Default agent harness** and **Default agent model** under Settings → Advanced, then
click the **Blobby** icon beside the VS Code and binocular buttons in a PR row.
Harness accepts an installed local provider ID or name (for example `codex`,
`claude`, or `copilotcli`). Model accepts an exact model ID, a unique display
name, or an unambiguous unqualified Codex model ID. Both settings are required;
unavailable or ambiguous selections fail before creating a session.

Blobby follows the isolation behavior of **New Session from Pull Request**:
Marmot locates the existing parent repository and gives VS Code that workspace,
`isolation: worktree`, and the PR URL. VS Code checks out the PR and owns the
worktree location, naming, and repository association. Marmot no longer creates
or opens a separate review folder in Branch mode. The regular VS Code button
continues to use the `wt.sh` naming rules described above.

A nonblank **Default agent prompt** starts that task with the PR URL appended. Blank
sends a hidden initialization turn instructing the agent to reply “Ready” and
wait without tools or edits, as the native PR action does. This uses the selected
harness/model and may consume model usage. Unlike the native picker, Marmot does
not attach a full PR snapshot. The session is only handed to the Agents window
after the host reports it ready. Trust and approvals remain controlled by VS Code;
Marmot does not mark folders trusted. Full Access is requested only when explicitly selected in Default agent permissions. Old Marmot-created
review worktrees are left untouched.

**Default agent permissions** selects the new session's permission preset before
its first message. For Codex use `default`, `auto-review`, or `full-access`.
Claude uses `default`, `acceptEdits`, `plan`, `auto`, or `bypassPermissions`;
Copilot uses `default`, `assisted`, or `autoApprove`. Blank preserves VS Code's
default. The live harness schema must allow the value and return it as effective;
otherwise the action reports an error before creating the session. Existing chats
are unaffected. The setting is stored as `default_agent_permissions`; the renamed
harness/model/prompt labels retain their existing TOML keys and saved values.

This uses VS Code's local Agent Host Protocol **1.1.0**, verified against VS Code
1.144.0, and requires `code agent endpoints` and `code --agents`. The adapter
checks the protocol version and requires one local editor host. Local connection
tokens are never saved or passed on the command line. On launch/send failure,
the error includes recovery information; prompts are not automatically retried.
Authentication and approvals remain managed by VS Code.

### Run an agent skill in a terminal

Click the **terminal icon** at the right of the Blobby button in a PR row. PR Marmot
prepares the same worktree as **Open in VS Code**, so the checkout is at the PR
head. Then it opens a new terminal tab in that folder and starts your agent CLI
with a skill on the PR URL. Example: a new iTerm tab that runs
`claude '/code-review https://github.com/owner/repo/pull/42'`. With no skill set,
the agent starts in the checkout and waits for your input.

Set three values in Settings → Advanced (also in `config.toml`):

| Setting | Key | Values |
| --- | --- | --- |
| Terminal | `terminal_app` | `iTerm` (new tab), `Terminal` (new window; a new tab needs Accessibility access), or a shell command that contains `{command}` and optionally `{dir}`. Blank is `Terminal`. |
| Terminal agent | `terminal_agent` | The agent command, with flags if necessary. Blank is `claude`. |
| Terminal skill | `terminal_skill` | The skill name, for example `code-review`. Blank starts the agent with no prompt. |

Claude Code gets `/skill <PR URL>`; Codex gets `$skill <PR URL>`
([Codex skills](https://learn.chatgpt.com/docs/build-skills)). The session is
interactive and runs in your login shell, so it uses your CLI login.
For `claude`, the tab removes `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN`
from the environment. These variables come before the subscription login
([authentication precedence](https://code.claude.com/docs/en/authentication#authentication-precedence)),
so the session uses your Pro, Max, Team or Enterprise plan and no API key.

A custom terminal command must return once the tab is open. Example for WezTerm:

```toml
terminal_app = "wezterm cli spawn -- zsh -lic {command}"
```

The first time, macOS asks to let PR Marmot control iTerm or Terminal
(System Settings → Privacy & Security → Automation).

### Build from source

For local development without Nix, use [mise](https://mise.jdx.dev/):

```sh
mise trust
mise install
mise run run -- --all-repos
```

[mise.toml](mise.toml) installs GitHub CLI and reads the Rust version, rustfmt,
and clippy from [rust-toolchain.toml](rust-toolchain.toml), using mise's
[Rust toolchain-file support](https://mise.jdx.dev/lang/rust.html#version-files).
The run task uses runtime Metal shaders on macOS, so Apple Command Line Tools
(`xcode-select --install`) suffice for this development path. Linux still needs
the native GPUI libraries listed below, plus Clang and pkg-config, installed
through the system package manager. Git must also be installed on either OS.

Requires Git, Rust through rustup (it installs the version `rust-toolchain.toml`
pins; dependency minimum 1.92, not tested), and the
platform dependencies required by GPUI. macOS additionally needs full Xcode and its Metal Toolchain. Linux
needs a working Vulkan stack plus fontconfig, xkbcommon, and the normal X11 or
Wayland development/runtime libraries.

```sh
curl -fsSL https://raw.githubusercontent.com/oliver-kriska/prmarmot/main/install.sh \
  | sh -s -- --from-source --repo owner/name
```

On macOS this installs `/Applications/prmarmot.app`, the same app the cask
manages, and links `~/.local/bin/prmarmot-cli` into it (`make install` from a
checkout does the same, replacing a Homebrew-installed app until the next
`brew upgrade`); on Linux it installs the `prmarmot` and `prmarmot-cli` binaries to
`~/.local/bin` by default. There are no prebuilt Linux packages yet.


## First run

1. Launch **PR Marmot** from Spotlight/Finder on macOS, or run `prmarmot` on Linux.
2. If prompted, sign in on the screen that appears (see
   [Signing in](#signing-in)), or complete `gh auth login` in Terminal and click
   **Retry**. Your token is never displayed.
3. The default **All repositories** scope shows open PRs involving your resolved
   GitHub login. Pick a specific repository for its complete scoped result.
4. Switch between **Involving me** (or **My PRs** in one repo) and **Review
   queue** in the title bar.

Click **Settings** in the bottom-right corner to edit reviewer suggestions,
the refresh interval, the theme, and the section order directly—no file
editing required.
Expand **Advanced** to configure issue links or copy the config-file path.
**Save** validates and applies changes without restarting; **Cancel** discards
your edits. Reviewer and issue-link changes reload the board, subject to the
GitHub rate-limit budget. Theme changes apply immediately on Save. Validation
errors appear beside the relevant fields and focus the first invalid input
(opening and scrolling Advanced when needed); a brief footer message confirms a
successful save.

![Editable Settings: the appearance, skin and colours under Look, and the reviewer suggestions](assets/screenshots/settings.png)

*Settings shown with fictional reviewer names. Environment-controlled fields
are disabled and labeled; saving other settings leaves their file values alone.*

## Signing in

PR Marmot reads GitHub with your own token and nothing else: there is no PR
Marmot account, no server of ours in the path, and the token never leaves the
machine it was stored on.

**Which sign-in PR Marmot uses.** A token you chose on purpose comes first:
one set for the run with `PRMARMOT_TOKEN`, then a personal access token you
pasted (**Use a token**, or `prmarmot-cli auth login --with-token`). Next comes
your GitHub CLI login: when `gh` is signed in to the host, PR Marmot uses it
even if you also signed in with GitHub here. The GitHub CLI is an OAuth app
that organizations' OAuth-app restrictions don't apply to; PR Marmot's own
sign-in is subject to them, so preferring it would quietly hide repositories
in organizations that restrict OAuth apps. To use that sign-in anyway, set
`[auth] mode = "token"` (or `PRMARMOT_AUTH=token`). Settings and
`prmarmot-cli auth status` say which one is in use, and whether a stored token
is sitting unused.

Without a GitHub CLI login, there are three ways in, in the order the sign-in
screen offers them:

- **Sign in with GitHub** — GitHub's OAuth *device flow*, against PR Marmot's
  own registration, so there is nothing to set up. The app shows an
  eight-character code, you open `https://github.com/login/device` and type it,
  and the app continues on its own. There is no client secret and no callback
  URL, which is why it works with no server. It asks for `repo` and
  `read:org`, and the token it stores keeps working until you sign out or
  revoke it at
  [Authorized OAuth Apps](https://github.com/settings/applications).
- **Use a token** — paste a personal access token. A *classic* token with
  `repo` and `read:org` reaches every organization you belong to, including
  their private repositories and ones that restrict OAuth apps, and reads CI,
  which a fine-grained token cannot. A *fine-grained* token needs **Pull
  requests: read** and **Metadata: read** and covers one resource owner: a
  token whose resource owner is you cannot see an organization's private
  repositories — they simply do not appear, with no error to explain it. To
  reach them, choose that organization as the resource owner when you create
  the token — an organization can require an owner's approval, or block
  fine-grained tokens altogether — and that token in turn leaves out your
  personal ones. A fine-grained token also never reads check runs, so CI
  shows as "hidden" and PR Marmot says so in one line.
- **Enterprise host** — a GitHub Enterprise Server hostname. GHES supports the
  device flow, but each instance is a separate app registration, so set
  `client_id` for it (below) or sign in with a token. On github.com you never
  need a `client_id`: the app carries its own.

The same three paths exist in the terminal:

```sh
prmarmot-cli auth login                     # device flow
gh auth token | prmarmot-cli auth login --with-token
prmarmot-cli auth login --host ghe.example.com
prmarmot-cli auth status
prmarmot-cli auth logout
```

**Where the token is kept.** macOS: the login keychain, service
`dev.prmarmot.auth`. Linux: `$XDG_STATE_HOME/prmarmot/auth.json`, mode `0600`.
Set `[auth] store = "file"` to use the file on macOS too — worth doing if the
keychain prompts you once per binary, which it does because keychain access
control is per-application.

**Disconnecting.** Settings → **Disconnect**, or `prmarmot-cli auth logout`,
removes the token from this machine. Revoking PR Marmot's access at GitHub is a
separate step you take at `https://github.com/settings/applications`: doing it
from the app would need a client secret, and PR Marmot has none by design.

**Environment overrides**, highest precedence first: `--host` / `--auth` flags
(CLI), then `PRMARMOT_HOST`, `GH_HOST`, `PRMARMOT_AUTH`, `PRMARMOT_CLIENT_ID`,
`PRMARMOT_TOKEN`, then the `[auth]` block in the config file. On the `gh` path
every `gh` call is told that host, so a GitHub Enterprise host set in PR Marmot
is the one `gh` queries, whatever `gh`'s own default.
`PRMARMOT_AUTH` takes `auto` (the default, in the order above), `gh`, `device`,
or `token`. `PRMARMOT_TOKEN` supplies a token for one run and is never written
to the store. It comes before a GitHub CLI login, which CI runners often have
through `GH_TOKEN`, so it is the right switch for CI:

```sh
PRMARMOT_TOKEN=$GITHUB_TOKEN prmarmot-cli mine --json
```

## Configuration

The config file is:

- `$XDG_CONFIG_HOME/prmarmot/config.toml` when `XDG_CONFIG_HOME` is an absolute
  path;
- otherwise `~/.config/prmarmot/config.toml`.

Every setting is optional. With no scope or repository, the app opens all
repositories:

```toml
scope = "all"                            # all | repo; clean default is all
repo = "acme/widgets"                    # remembered specific repository
repos = ["acme/widgets", "acme/api"]    # extra repo-picker entries
pinned_repos = ["acme/widgets"]          # toolbar shortcuts, maximum 12
refresh_secs = 300                       # default 300; hard floor 30
theme = "system"                         # system | light | dark
colors = "classic"                       # classic | studio | mineral | a theme file's name
skin = "classic"                         # classic | glacier
view = "authored"                        # authored | review | all
notifications = true                    # transition alerts while app runs
notification_sound = true
notify_all_needs_action = false         # watched PRs still notify
dock_badge = true                       # macOS; no-op on Linux
automatic_update_checks = true          # latest stable release, at most daily
stale_after_days = 3                    # waiting this long for a reviewer is stale
agent_authors = ["copilot*"]            # agent-authored on top of GitHub's Bot accounts; * matches anything
section_order = ["available", "await"]  # these sections first, the rest in default order
hidden_sections = ["done"]              # sections no view shows (the eye in Settings → Section order)
details_position = "auto"               # auto | bottom | right

# Folded sections, per view (my_prs, involving_me, review, all_open).
# A view left out folds only Snoozed.
[collapsed_sections]
review = ["snoozed", "done"]

# Suggestions used only in the authored-PR “no reviewers” note.
default_reviewers = ["alice", "bob"]     # any repository without an entry below

[repo_reviewers]
"acme" = ["carol", "dave"]               # every repository owned by acme
"acme/api" = ["erin"]                    # this repository (wins over "acme")
"acme/sandbox" = []                      # suggest nobody here

# Fallback when Linear's bot comment on the PR names no issue:
[issue_link]
pattern = "PROJ-[0-9]+"                  # matched in the PR title, else the branch name (any case)
url_template = "https://linear.app/acme/issue/{id}"

[window]
width = 1440
height = 860

[auth]
host = "github.com"                      # or a GitHub Enterprise Server host
client_id = "Iv1.xxxxxxxxxxxx"           # only for a GHES host; public by design
mode = "auto"                            # auto (see Signing in) | gh | device | token
store = "auto"                           # auto (keychain on macOS) | keychain | file
```

### Look

Three settings decide how the board looks, each on its own: **Appearance**
(`theme`: light, dark or the system's), **Colours** (`colors`) and **Skin**
(`skin`). The defaults draw the app exactly as it has always looked.

`colors` picks a colour set. Three are built in: `classic`, `studio` (cool,
layered) and `mineral` (warm stone and paper), each with a light and a dark
side that meet WCAG AA on every surface the board draws text on. To use your
own, save a theme file in the `themes` folder beside the config file
(`~/.config/prmarmot/themes/`) and set `colors` to the theme's name; Settings
lists every theme found there. The file is a
[gpui-component theme](https://github.com/longbridge/gpui-component/blob/main/crates/ui/src/theme/schema.rs)
(JSON): a `themes` list, each with a `name`, a `mode` of `light` or `dark`,
and `colors` keyed like `background`, `foreground`, `muted.foreground`,
`primary.background`, `link`, `danger.background`, `table.hover.background`.
A light and a dark theme of one name, or in one file, follow the appearance
together; a theme with one side only is drawn in that side's mode. A theme whose text falls under 4.5:1 contrast is still used, with a
warning in Settings; a file that can't be read is listed in the config banner.
Type size and corner radii are the app's own and no theme changes them.
`scripts/demo/theme-sample.json` is a complete example.

`skin` decides how the elements are drawn. `classic` is the full-width table.
`glacier` sets the table on an inset sheet with rounded corners and a shadow,
gives each section a rail and a count capsule in its tone, parts rows with a
hairline instead of zebra striping, marks the selected row with a rail, and
puts a failing check or a blocking note (a conflict, failing CI) in a capsule;
passing, approved, routine and waiting states stay a dot and a word, and an
approved section's rail is quiet too. The current repository, Pin, the quick
filters and the selected view all say "on" the same way: a tint of the link
colour under the text, a step bolder. The Title column gets the room its
longest title needs first; the Note column takes the rest and shortens its
tail, but never its first phrase. Both skins draw with any colour set. In
every look, the selected segment of a Settings control is filled, edged in
the link colour and set bolder, and with Studio, Mineral or a theme file the
Save button and the sign-in buttons take the set's own accent.

Appearance, Colours and Skin preview immediately in Settings. **Preview on
board** moves the same draft to a compact panel without losing your selection,
filters or unsaved fields. **Cancel** restores the original look without saving
or fetching; only **Save** persists it. Classic and Glacier have visual choices.
Glacier's chrome uses native blur and static grain on macOS, with opaque surfaces
on Linux or with Reduce Transparency. Tables and dialogs keep their theme
backgrounds. Short entrance transitions respect Reduce Motion and stop when
finished; nothing loops while idle.

### What `default_reviewers` does—and does not do

`default_reviewers` and `[repo_reviewers]` are static hints. When one of
**your** non-draft PRs has no pending reviewer request and no qualifying
completed review, its Note can say, for example, “assign alice + bob.” PR Marmot
picks the list for the PR's repository (`"owner/name"`), else for its owner
(`"owner"`), else `default_reviewers`; keys are case-insensitive, and an empty
list suggests nobody. It does **not** assign those people, validate that they
are suitable for the repository, read or implement `CODEOWNERS`, or infer GitHub
ownership. Settings edits `default_reviewers`; edit `[repo_reviewers]` in the
file. `PRMARMOT_DEFAULT_REVIEWERS` replaces only `default_reviewers`.

Issue links are optional and tracker-agnostic. `{id}` in `url_template` is
replaced with the first identifier matched by `pattern`; no tracker or project
prefix is built in. The template must be an `http://` or `https://` address
with `{id}` in it; anything else is reported in the config banner and ignored,
since the link is handed to the system's URL opener.

CLI options override environment variables, which override the config file:

- `PRMARMOT_REPO`
- `PRMARMOT_SCOPE` (`all` or `repo`)
- `PRMARMOT_REFRESH_SECS`
- `PRMARMOT_THEME`
- `PRMARMOT_DEFAULT_REVIEWERS` (comma-separated)
- `PRMARMOT_ISSUE_PATTERN` and `PRMARMOT_ISSUE_URL_TEMPLATE` (use together)

Use `--all-repos` or `--repo owner/name` to choose scope explicitly. The app
persists scope and the last specific repository independently, plus theme,
starting view, window size, pinned repos,
and saved Settings back to valid TOML while preserving comments and unrelated
settings. It refuses to overwrite an unparseable config. Manual file edits
require a restart; changes saved in Settings do not.

## Using PR Marmot

Every feature, with its limits and the version it shipped in, is listed in
[FEATURES.md](FEATURES.md).

- **Shortcuts:** the footer opens the full keyboard reference. Character shortcuts
  work from dashboard controls, but never while typing in search, the repo picker,
  or Settings. Arrow keys, Enter, and Space belong to the focused control;
  choosing a repository in the picker gives them back to the board.
- **Views:** click **Involving me** (or **My PRs**) / **Review queue** /
  **All open**, press `1` / `2` / `3`, or press `v` to cycle. All open needs one
  repository, so its tab is disabled while **All repositories** is selected.
- **Navigate:** `↑` / `↓` selects; `Enter` or `o` opens the PR; `y` copies its
  URL with a brief footer confirmation; double-clicking a row opens it.
- **Select several:** `⇧`-click a range, `⌘`-click (`Ctrl` on Linux) to add or
  remove one, `⇧↑` / `⇧↓` to extend, `⌘A` for every PR on screen. The footer
  counts them; `Enter` opens them (up to 10), `y` copies their URLs, `Y` copies
  them as a list, `w` and `s` watch or snooze them all, and the right-click menu
  has the same with the four copy formats. `Esc` goes back to one row.
- **Inspect:** press `Space` or click **Details**; `Esc` closes the panel.
  Select text in the panel and press `⌘C` (macOS) or `Ctrl+C` (Linux) to copy it.
  The **Copy** menu offers the PR number, title, URL, or all details without selecting text.
- **Share a group:** hover a section header (e.g. **Awaiting review**) and click
  **Copy**, or right-click the header. **Copy list for Slack & docs** pastes titled
  links into Slack, Teams, Google Docs, email, Notion, Linear, and Jira; **Copy
  Markdown for GitHub** is plain Markdown for GitHub, Discord, and editors; **Copy
  as table** suits docs and slides; **Copy URLs** is one link per line. Press `Y`
  to copy the selected PR's group as a list. Copies respect the active search.
  On Linux the list and table copy as plain text.
- **Pickup age:** the Note ends with how long a PR has waited for a reviewer
  (`· 16h`, `· 3d`), in amber once it has waited `stale_after_days` (default
  3). A PR requested from you counts from your latest review request (or, when
  only your team was asked, the team's); your own PR counts from its
  longest-standing pending request; an available PR, or yours with no reviewer
  requested, counts from when it opened. Every wait starts no earlier than the
  last "ready for review", and drafts and PRs someone already reviewed show
  none. **Requested from you**, **Available to review**, and **Awaiting
  review** list the longest wait first. When only a team was asked and nobody
  has reviewed, the Note says "team requested, nobody responded"; with nobody
  asked at all, your PR's Note says "no reviewers".
- **Evidence:** "CI failing" names the failing checks ("CI failing — lint,
  test (macOS)") and "changes requested" names who asked ("changes requested
  by bob"), in the Note and the notification. Details' Checks line ends with
  the failed checks, each one a link that opens its run, and its Unresolved
  comments line with the files the open threads are on. The CLI's JSON
  carries `failed_checks` with each run's URL and `unresolved_paths`. "New
  commits since your review" counts them ("3 new commits since your review",
  "20+" past the newest 20 read).
- **Merge queue:** a PR in its repository's merge queue says so instead of
  "mergeable": "approved — in merge queue, position 2" while it waits,
  "approved — merging" once the queue has it, and "approved — merge queue
  couldn't merge it" when the queue gave up. GitHub merges a queued PR in
  its turn, so nothing asks you to press merge. The CLI's JSON carries
  `merge_queue` with the state and position.
- **Sections:** a section has one name in every view. In **Involving me**
  and **All open**, someone else's PR that nobody was asked to review and
  nobody has reviewed is under **Available to review**, as in the Review
  queue. Hover a section's title (**Awaiting review**, **Needs action**, …)
  for one sentence on what puts a PR there.
- **Section order:** by default, what is done leads (**Approved**), then what
  needs you, then what waits, then **Drafts**. Settings → **Section order**
  changes it for every view at once (up and down buttons, **Reset to
  default**), saved as `section_order` in the config file; the CLI follows it.
  Each view shows the sections it has in that order, and Snoozed stays last.
- **Folding:** click a section's header, or press `c`, to fold it; a folded
  section keeps its count and says what it holds ("1 failing CI · 1 merge
  conflict", "longest wait 4d"). Each view remembers what you folded.
- **Quick filters:** **Needs you**, **Changed**, **Stale** and **Snoozed**
  beside Search narrow the board with one click, each with its count.
- **Details beside the table:** when the table has enough room beside the
  480 px details panel, Details opens on the right; otherwise it opens below. Settings
  → **Details position** can pin it to either place.
- **Size band:** in the **Review queue** and **All open**, the Note ends with
  how big the change is: **Small** (at most 100 changed lines and at most 10
  files), **Large** (more than 400 lines or more than 30 files), or **Medium**
  otherwise. Changed
  lines are additions plus deletions, as GitHub counts them, so lockfiles and
  generated files count too. A PR whose counts GitHub didn't report shows no
  band. Hover the Note or open Details for the line and file counts. The band
  is never turned into a time estimate. The thresholds follow Google's
  [small-change guidance](https://google.github.io/eng-practices/review/developer/small-cls.html)
  and the SmartBear/Cisco finding that reviews catch less beyond 200–400 lines.
  **Smallest first** (Review queue toolbar) lists **Requested from you** and
  **Available to review** by band, then by changed lines, then longest wait;
  PRs without a band come last, and other sections keep their order. It lasts
  until you quit.
- **Changes:** a blue row marker survives restarts until you actually select the
  PR; hover it to see what changed (new commits, CI, reviews, requests, comments).
  **Changed** (with the count of changed PRs matching the search) filters the
  loaded rows; a restored selection does not clear it.
- **Watch:** press `w` on a selected PR. Watches are FIFO-bounded at 50 and are
  refreshed through one batched GraphQL operation, including watched PRs outside
  the active search. Notifications are semantic transitions, suppressed for the
  first successful observation after launch and for the focused selected row.
- **Snooze:** press `s` for one hour, until tomorrow (09:00 the next day, your
  time zone, including daylight-saving changes), waiting on a person, waiting for terminal CI, or
  review-again-when-changed; the digit on each choice picks it from the
  keyboard. Snoozed rows move to a collapsed group and do not contribute
  attention alerts or counts until they wake. **Snoozed** (with its count)
  shows or collapses that group.
- **Search loaded rows:** click **Search**, press `/`, or press `⌘F` (`Ctrl+F`
  on Linux, or **Edit → Find**). Words match PR number, repository, title,
  author, label, issue, and Note; several words narrow together, and quotes keep
  a phrase whole (`"merge conflict"`). The count beside the box says how many
  loaded PRs match.
  - `label:NAME`, `author:LOGIN`, and `repo:OWNER/NAME` keep PRs whose label,
    author, or repository is exactly that, ignoring case. Quote values with
    spaces: `label:"help wanted"`. After a space or Enter a term becomes a
    chip. Words, labels, and `is:stale` must all match; several `author:` or
    `repo:` chips keep PRs matching any one of them, as GitHub does.
  - In **All open**, `label:` and `author:` chips are sent to GitHub's search
    (one request, after you stop typing), so `label:bug` finds every open bug
    PR in the repository and the header says "N match". `author:dependabot`
    finds the bot's PRs too. Words and `is:stale` still check only the loaded
    PRs, and while more are left to load a line under the header says so.
  - `is:stale` keeps PRs that have waited `stale_after_days` or longer for a
    reviewer (see **Pickup age**).
  - `is:agent` keeps PRs a coding agent or bot opened, `is:human` the ones a
    person opened. GitHub's `Bot` accounts count (Copilot, Claude, Dependabot
    and the like); `agent_authors` in config.toml adds logins or `*` patterns
    for an account an agent opens PRs from. An agent's PR that no person has
    reviewed reads "no human has looked yet" (a `Bot` account's review does
    not count, and a plain comment is not a review). The **Agents** button
    beside **Stale** toggles the chip.
  - Click a label (in the table or in Details), an author, or a repository to
    add it. **+n** lists the labels that didn't fit.
  - A chip's × removes it, and Backspace in an empty box removes the last one.
    The × at the right clears the search. An empty search closes when you leave
    it.
- **Header:** it shows how many PRs this view has loaded, how many of them
  need you, and how many of them you watch or snoozed. "Need you" is the Dock
  badge's rule counted over the view on screen, without snoozed PRs: your own
  PRs under Needs action plus Requested from you. A teammate's PR under Needs
  action and Available to review (nobody asked you) never count. All open
  also says how many of the repository's open PRs are loaded ("60 of 759
  open"). The Dock badge adds up My PRs and the Review queue, whichever view
  is on screen. Hover the header for the explanation, including how many of
  the PRs you follow, in any view, each refresh checked. The "need you"
  count is a button: click it and the board keeps only those PRs, with a
  check mark on the count and "29 of 30 loaded" in the toolbar; click it
  again to see everything. It is lit in the tone of the most urgent of them
  (red with failing CI or a conflict, amber otherwise) and grey when nothing
  needs you.
- **Refresh:** `r` refreshes immediately. Automatic refresh defaults to five
  minutes and the header shows the last sync time and GitHub API budget. If the
  initial load fails, click **Retry**; rate-limit pauses still wait for their budget.
  Once the displayed snapshot is one refresh interval old, a banner above the
  table says **Showing older data**, gives its age and the refresh status, and
  warns that PRs may already have changed or merged. It stays until fresh data
  arrives, including when a refresh fails or pauses.
- **Updates:** by default PR Marmot checks the latest stable GitHub release on
  launch and at most once per day. A header banner opens the verified release
  page for direct installs. Homebrew installs stage a detached helper and quit
  only after it starts; the helper upgrades the `prmarmot` cask after the app
  exits, reopens it, and reports failures on the next launch.
- **Repositories:** **All repositories** is always first in the searchable
  picker. Choosing a repository performs a fresh repository-scoped request—it
  never filters the truncated global page and pretends it is complete. **Pin**
  adds an in-app shortcut and **Pinned** removes it. Up to 12 pins persist in
  order. Pins do not fetch in the background, but a repository you come back
  to shows the rows it had at once and refreshes them behind the table.
- **Theme:** `t` cycles system → light → dark.
- **Quit:** use **PR Marmot → Quit PR Marmot**, `⌘Q` on macOS, or `Ctrl+Q` on Linux.
  The global shortcut works even in Settings and text inputs, and closing the
  window quits too.

Mutable attention state is stored separately from preferences under
`$XDG_STATE_HOME/prmarmot` (or `~/.local/state/prmarmot`), namespaced by GitHub host
and account. Writes are bounded, coalesced, and atomic. On macOS/Linux, board
and attention snapshots and their temporary files are owner-readable/writable
only (0600); startup also restricts existing regular snapshot files. These are
file permissions, not encryption. A corrupt or newer state
file is preserved and reported in the footer rather than overwritten. The board
itself is kept there too (`board-<host>-<account>.json`): the rows every queue
last loaded, so a launch shows them while the first refresh runs; a file another
version wrote is ignored. If the app ever panics, `panics.log` in the same
directory gets one line (time, version, thread, source location, never the
message), kept under 64 KiB.

![Selected stacked pull request with its reviewer, label, and stack-layer details](assets/screenshots/pr-details.png)

*Select a row and open Details to inspect its loaded metadata: labels, the
Note, author, CI and its checks counted by state, reviewers, and reviews.
Scroll the panel for the rest,
including the stack layer and base branch. This example uses fictional data;
opening the panel makes no additional GitHub request.*

## Terminal and agent CLI

`prmarmot-cli` prints the same **My PRs**, **Review queue**, and **All open**
views in a terminal, as Markdown, or as JSON for coding agents. It uses the app's GraphQL
query, categorization, Notes, sections, stack grouping, config file, and
sign-in — either a token you stored with `prmarmot-cli auth login` or the `gh`
CLI's, see [Signing in](#signing-in). It has no GPUI dependency, so it builds
without Metal. The CLI reads PR Marmot's watch and snooze state but never writes
it, and never clears a changed marker.

The app installers above already put it on `PATH` (the binary lives inside
`prmarmot.app`, so app updates update it). Without the app:

```sh
cargo install --locked --git https://github.com/oliver-kriska/prmarmot prmarmot-cli
# or, from a checkout: make cli  (-> target/release/prmarmot-cli)
```

```sh
prmarmot-cli mine                      # My PRs (Involving me across all repositories)
prmarmot-cli mine --all-repos --authored   # only PRs you opened, in any repository
prmarmot-cli review --all-repos        # Review queue across repositories
prmarmot-cli mine --changed            # only PRs changed since you last looked, with what changed
prmarmot-cli review --stale            # only PRs that have waited too long for a reviewer
prmarmot-cli review --agent            # only PRs a coding agent or bot opened (--no-agent: a person's)
prmarmot-cli review --filter 'label:"help wanted" is:stale'   # the app's search, in the terminal
prmarmot-cli review --sort smallest    # small changes first, by the app's size band
prmarmot-cli all --repo acme/api --filter 'label:bug'   # every open bug PR in one repository
prmarmot-cli review --json | jq '.sections[] | select(.key == "todo") | .prs[].url'
prmarmot-cli watch review --events 1   # block until something in the queue changes
prmarmot-cli pr acme/api#42            # one PR in full: Note, evidence, reviews, checks, wait
prmarmot-cli report --since 1d         # standup: merged, opened, still needs you, awaiting review
prmarmot-cli watch --pr acme/api#42    # follow one PR until it merges or closes
prmarmot-cli watch --pr acme/api#42 --until ci-pass --timeout 30m   # wait for green CI
prmarmot-cli auth login                # sign in without the GitHub CLI
prmarmot-cli auth status               # which account and token this machine uses
```

Scope follows the app: `--repo owner/name` or `--all-repos`, then
`PRMARMOT_REPO` / `PRMARMOT_SCOPE`, then `config.toml`. A repository that doesn't
exist or that your `gh` account can't see is an error (exit 1), not an empty
list. `all` lists one repository's open PRs, so without one it exits 2 before
asking GitHub anything. `--watched` keeps only
PRs you watch in the app. `--stale` keeps only PRs that have waited
`stale_after_days` (default 3) or longer for a reviewer, by the app's
**Pickup age** rule; table and Markdown Notes end with the wait
(`· waiting 3d`, marked `(stale)`). In `review` and `all`, Notes also end with
the **Size band** (`· Small`). In `review`, `--sort smallest` lists the pickup
sections the
way **Smallest first** does (`--sort wait`, the default, lists the longest wait
first). `--snoozed` expands the Snoozed group, which is
otherwise shown as a count. `--pages N` loads up to five result pages, the same
cap as **Load more**.

`--filter "<query>"` runs the app's search box over the loaded PRs, with the
same grammar the desktop search field uses, so a saved query means one thing in
both places. Bare words match the number, repository, title, author, labels,
linked issue and Note; `label:NAME`, `author:LOGIN`, `repo:OWNER/NAME`,
`is:stale`, `is:agent` and `is:human` match a whole field; quote a value that has spaces
(`label:"help wanted"`); every term must match, and matching ignores case.
Several `author:` or `repo:` terms keep PRs matching any one of them, as
GitHub's search does. `is:stale` uses the same `stale_after_days` as `--stale`.
In `all`, the `label:` and `author:` terms go to GitHub with the search, so
they cover the whole repository; words and `is:stale` check only the loaded
PRs, and the footer says so while more are left to load. The grammar lives in
`prmarmot-core` and is pinned by a golden test, so the desktop app, the CLI and
future front ends cannot drift on what a query means.

**Formats.** The default is a width-aware table on a terminal and Markdown when
piped. `--format markdown` gives one GitHub-flavored table per section with
linked PRs. `--json` emits `prmarmot-cli/board@1`:

- **Envelope:** `viewer`, `mode` (`authored`, `review`, or `all`), `scope`,
  `sort` (`wait` or `smallest`), `count`, `total` (how many PRs GitHub's search
  found, loaded or not; null for `review`), `truncated`,
  `more_pages_available`, `rate_limit`, and `sections`.
- **Sections:** each has a stable `key` (`my_approved`, `approved`, `action`, `awaiting_my_response`, `awaiting_my_review`, `awaiting_my_teams_review`, `await`, `todo`,
  `available`, `done`, `draft`, `snoozed`), a `label`, an `explanation` (what
  puts a PR there, the app's hover text), and its `prs` in display
  order. `awaiting_my_teams_review` holds pending reviews requested from your teams in
  Involving me, unless your review is also requested directly.
  `my_approved` holds your own approved PRs waiting to merge, under **My PR approved**
  at the top; `approved` holds other authors’ approved PRs.
  `done` holds PRs you already reviewed in the Review queue, and other authors’
  waiting PRs you already reviewed in Involving me and All open. Unanswered
  comments stay under **Reviewed**, with a note that they wait on the author;
  an author's reply to your thread returns the PR to your attention.
  `awaiting_my_review` holds other authors’ remaining PRs; `await` holds your own
  under **Awaiting their review**. `awaiting_my_response` holds your PRs whose
  **Unanswered** count is greater than zero. Answered threads and review feedback
  alone do not put a PR in that section. These groups can be ordered and collapsed independently.
- **PRs:** each carries the facts behind the row: `category`, `ci`, `conflict`,
  `review_decision`, `requested_reviewers`, `reviews`, `my_review`,
  `unanswered_threads` (unresolved threads awaiting an author reply; null when unknown),
  `unresolved_threads` (with `unresolved_threads_capped` when the PR has more
  threads than the newest 100 that were read, `replied_threads` for the ones
  you answered last, and `returned_threads` for the ones you opened on someone
  else's PR that they answered), `labels`, `issue`, `stack`, `base_pr` (the unique
  loaded parent PR number, independent of native stack membership, or null),
  typed `blockers`, and the
  plain-text `note`. `waiting_since` is the pickup age's start (null when the
  PR isn't waiting for a reviewer; for a PR its author's reply returned to
  you, the moment of that reply) and `stale` says whether it has waited
  `filters.stale_after_days` or longer. `size` has `band` (`small`,
  `medium`, `large`), `additions`, `deletions`, and `changed_files`, or is
  null when GitHub didn't report the counts. It also has an `attention` object with
  `watched`, `snoozed`, `changed`, and `changes`.
- **Reviews:** `reviews` has one standing review per other reviewer, and
  `my_review` is yours (`NONE` if you haven't reviewed). A standing review is
  the reviewer's latest, except that a later comment doesn't cancel an
  approval or a change request. A later change request or a dismissal does.
  The app's Review column and sections use the same rule.

Within `@1`, fields are only ever added, and a field's set of values can grow:
since v0.9.1, `ci` can be `hidden`, meaning the token may not read checks (a
fine-grained token never can). Treat a value you don't know as unknown rather
than as an error.

**JSON Schema.** Every format is described by JSON Schema (draft 2020-12):
[`cli/schema/board-v1.schema.json`](cli/schema/board-v1.schema.json) for
`--json` views, [`cli/schema/event-v1.schema.json`](cli/schema/event-v1.schema.json)
for each `watch` line, [`cli/schema/pr-v1.schema.json`](cli/schema/pr-v1.schema.json)
for `pr`, and [`cli/schema/report-v1.schema.json`](cli/schema/report-v1.schema.json)
for `report`. The event, pr and report schemas reuse the board schema's PR object.
Because fields are only ever added within `@1`, the schemas accept fields they
don't list. Validate against them or generate types from them, but ignore
fields you don't know. The CLI's tests check its real output against every
schema and fail on any field the schemas don't describe.

**Watch.** `prmarmot-cli watch [mine|review]` polls at your `refresh_secs`
(default five minutes). `--interval` can override it but never goes below 30
seconds, because the CLI shares your GitHub API budget with the app. Each poll
is one request, the same as an app refresh. Changes are measured from one poll
to the next.

The first line is a `ready` event; each change after that is one line. Lines are
text on a terminal and NDJSON (`prmarmot-cli/event@1`) when piped:

| `type` | When | Payload |
| --- | --- | --- |
| `ready` | first successful poll | `count`, `scope`, `interval_secs`, `rate_limit`; with `--pr`, also `until` and `timeout_secs` |
| `changed` | a semantic transition (commits, CI, conflict, reviews, requests, comments) | `kind` (`merge_conflict`, `changes_requested`, `review_again`, `ci_passed`, `changed`), `title`, `body`, `changes`, full `pr` |
| `added` | a PR entered the view | full `pr` |
| `removed` | a PR left the view | `status` (`merged`, `closed`, `open`, `inaccessible`, `unknown`) and `pr` summary |
| `rate_limited` | budget below the reserve or GitHub refused | `retry_in_secs` (clamped to 60–900) |
| `error` | a poll failed after `ready` | `message`, `retry_in_secs` |
| `until` | last line of a `--until` or `--timeout` wait | `outcome` (`met`, `unmet`, `timeout`), `condition`, `reasons`, `until`, `timeout_secs`, and `pr` as last seen |

When a PR is removed, the CLI spends one small extra request to learn whether
it was merged or closed. `--events N` exits after N `changed`/`added`/`removed`
events. `--watched` limits events to watched PRs. Snoozed PRs stay quiet unless
you pass `--snoozed`.

`watch --pr owner/name#N` (or the PR's URL) follows one pull request in any
repository instead of a view, one small request per poll. Its events are the
same; the stream ends with `removed` when the PR merges, closes, or becomes
inaccessible.

**Waiting for a condition.** With `--pr`, `--until CONDITION` turns the follow
into a wait whose exit code is the answer, so scripts and agents don't have to
parse events:

| `--until` | Met (exit 0) when | Unmet (exit 5) when |
| --- | --- | --- |
| `ci-pass` | the checks are green (a cancelled or skipped check doesn't fail them), or the PR merged | CI fails |
| `approved` | GitHub's review decision is approved, or the PR merged. Without branch protection there is no decision, so the standing reviews decide: at least one approval, yours included, and no change requests. A comment after an approval doesn't cancel it | changes are requested |
| `mergeable` | approved, CI green, no conflict, not a draft, no unresolved comments (the board's "waiting on others" group), and GitHub reports a clean merge state (nothing blocking, branch up to date); or the PR merged | CI fails or changes are requested |
| `merged` | the PR merged | — |

- **When a wait ends early:** a merge ends any wait as met, because there is
  nothing left to wait for. The `until` event then names `merged` as the
  condition and lists the conditions that were never seen under `reasons`
  (`not_seen`). Any condition is unmet once the PR closes without merging or
  becomes inaccessible. Requested changes don't end a `ci-pass` wait.
- **PRs without checks:** a PR with no checks never passes `ci-pass`, so bound
  that wait with `--timeout`.
- **Several conditions:** repeat `--until` or comma-separate it
  (`--until approved,merged`) to stop at whichever holds first. The wait is
  unmet only once none of them can hold.
- **When it checks:** conditions are checked on every poll, including the
  first, at no extra requests.
- **Timeout:** `--timeout 30m` (also `90s`, `2h`, `1h30m`) gives up with exit 6.
  The last check lands on the deadline when the 30-second floor allows it.
  `--timeout` also bounds a plain `--pr` follow.
- **The last line:** the stream ends with an `until` event naming the met
  condition, or the reasons (`ci_failed`, `changes_requested`, `closed`,
  `inaccessible`), or the timeout.
- **Not with `--events`:** `--until` can't be combined with `--events`.

**Exit codes:** `0` ok, `1` GitHub, network, or file error, `2` usage error, `3` `gh`
missing or not signed in, `4` rate limited, `5` a `--until` condition can no
longer be met (CI failed, changes requested, or the PR closed without merging or
became inaccessible), `6` `--timeout` reached. Errors go to stderr; stdout carries only
the view or events.

**Coding agents:** the CLI embeds a skill,
[`cli/skills/prmarmot-cli/SKILL.md`](cli/skills/prmarmot-cli/SKILL.md). It
teaches an agent when to reach for the CLI, which JSON fields matter, how to wait
with `watch`, and what the CLI cannot do.

```sh
prmarmot-cli skill            # print it
prmarmot-cli skill install    # install to ~/.claude/skills/prmarmot-cli (or $CLAUDE_CONFIG_DIR/skills)
prmarmot-cli skill install --agent agents   # ~/.agents/skills: Codex, Copilot, Cursor, Gemini CLI, OpenCode, Amp
prmarmot-cli skill install --agent all      # both
```

`skill install` leaves an identical copy alone. It refuses to overwrite an
edited copy, a copy from another version, or a symlink unless you pass
`--force`. `--dir DIR` installs into any other skills directory. After an
upgrade, rerun it with `--force` to refresh the installed copy.

**Shell completions:** `prmarmot-cli completions SHELL` prints a completion
script for commands, flags, and flag values such as `--format`, `--until`, and
`--agent`. The Homebrew cask installs all three. `install.sh` and
`make install` link the bash or fish script for your login shell into the app,
so updates refresh it, and print the zsh line below. To install one yourself:

```sh
# bash (with bash-completion), or eval "$(prmarmot-cli completions bash)" in ~/.bashrc
prmarmot-cli completions bash > ~/.local/share/bash-completion/completions/prmarmot-cli
# zsh: a directory on $fpath, added before compinit in ~/.zshrc: fpath=(~/.zfunc $fpath)
mkdir -p ~/.zfunc && prmarmot-cli completions zsh > ~/.zfunc/_prmarmot-cli
# fish
prmarmot-cli completions fish > ~/.config/fish/completions/prmarmot-cli.fish
```

The scripts don't change between runs. Regenerate them after an upgrade so they
include any new flags.

## Data and queue limits

Repository discovery runs once the first board has loaded (or when you open the
picker first), and **Repos** retries it. Discovery is
limited to 1,000 repositories (10 pages); configured, pinned, and current repos
remain available if discovery fails. GitHub permissions and organization SSO
determine what is visible.

Each initial involvement/authored search returns up to 60 PRs. In
all-repositories scope, candidates are limited to PRs involving your resolved
login, most recently updated first; PR Marmot never broadens this to arbitrary
other-authored public PRs.
Review queue uses one GraphQL operation with two search aliases: up to 60
explicitly requested PRs and 60 other-authored candidates, then keeps available
candidates only when they have no pending user or team reviewer request. Your
own PRs are excluded from the review queue. This is based on **review requests**,
not issue assignees.

All open needs one repository and searches `repo:OWNER/NAME is:pr is:open`,
most recently updated first, 60 PRs per page, plus any `label:` and `author:`
chips. The same request asks the Review queue's `review-requested:` search for
up to 100 PR ids, so **Requested from you** holds the same PRs in both views,
and costs 4 GraphQL points, like My PRs.
The header shows GitHub's total, so a filtered or truncated list is never
passed off as complete. Opening All open doesn't make other people's PRs
notify you or count on the Dock badge: only PRs you watch, your own, and those
requesting your review are followed.

GitHub stops a GraphQL request after about 10 seconds, and a page of 60 PRs
spread over many repositories can take longer. When GitHub gives up on a page,
PR Marmot asks again at once for 30 PRs, and that view loads 30 at a time,
Load more included, until you quit or change the repository.

A **partial results** notice means GitHub has another page. **Load more** can
advance each active search to a maximum of five pages: at most 300 authored
results or 600 review candidates before filtering and deduplication. An
available-candidate page can add no visible rows after filtering. Refreshing,
including automatic refresh, returns to page one; a failed page request keeps
the rows already loaded.

Pickup age comes from each PR's latest 10 review-request and ready-for-review
timeline events, fetched in the same request (the review-queue refresh costs 8
GraphQL points instead of 7; My PRs still costs 4). A request older than those
10 events counts from when the PR opened. The size band's `additions`,
`deletions`, and `changedFiles` are plain fields and cost nothing; per-file
data (to leave lockfiles or generated files out) would need a request per PR,
so the band doesn't use it.

Search and Details operate on the loaded snapshot and make no per-PR request.
Reviewer, label, thread, and stack information is subject to the GraphQL
query's per-PR limits. The newest 60 reviews and newest 100 review threads are
read, and a PR with more threads shows its unresolved count as a minimum
("5+"). CI comes from the latest commit's checks counted by state, so a
cancelled or skipped check doesn't make it fail (GitHub's combined check status
reads failing for any cancelled check). A watched PR already seen merged is no longer fetched.
Native stack metadata takes precedence. Otherwise, branch trees match exact
base/head branch names within a repository, never labels, shared commits or
same-named branches in forks. Ambiguous parents and cycles are left ungrouped.
Only loaded PRs participate: Load more can connect a missing parent, and refresh
rebuilds the tree. Counts say "loaded PRs", not a complete stack size; related
PRs still stay in their own sections, with partial coverage shown.

## Build and develop

Nix is optional. The Nix flake supplies Rust, Cargo, rustfmt, Clippy, `gh`, and
GPUI's Linux libraries. On macOS, the shell uses the active local Xcode for Clang,
the Apple SDK, `libclang`, Metal, and `metallib`.
The macOS Nix package uses GPUI's runtime shader compilation instead, so
`nix build` does not need the external Xcode Metal compiler.

```sh
nix develop
gh auth login                    # first time, or when credentials have expired
cargo run -p prmarmot -- --repo owner/name

# Or build/run through the flake:
nix build
nix run . -- --repo owner/name
```

With direnv, `direnv allow` loads the same shell whenever you enter the
directory.

The workspace contains the GPUI app and three UI-independent crates:
- `core/` holds GitHub transport, categorization, Notes, board layout, and change
  detection.
- `local/` holds the config file and attention state, shared by the app and the
  CLI.
- `cli/` is `prmarmot-cli`.

Current UI dependencies are `gpui-component 0.6.1` and `gpui-pre` /
`gpui-pre-platform 0.3.5`.

```sh
make check      # fmt check + clippy -D warnings + tests for core, local, cli (same as CI)
make build      # debug GPUI app build
make cli        # release build of prmarmot-cli (no Metal)
make verify     # full-workspace fmt, clippy, and tests
make hooks      # install repository git hooks
```

`make check` and CI intentionally compile only the GPUI-free crates, so they do
not need Metal. `make build`, `make verify`, and the pre-push hook compile the GPUI
binary and need the platform graphics toolchain. On macOS, if `metal` is
missing, run:

```sh
xcodebuild -downloadComponent MetalToolchain
```

Run without installing:

```sh
cargo run -- --repo owner/name
cargo run -- --repo owner/name --review
```

Build a local Mac app only after quitting any running installed instance:

```sh
make install
```

The categorization behavior is pinned against the original shell prototype by
golden tests in `core/tests/parity.rs`. Fix the port when parity fails; do not
change golden expectations to make a failing implementation pass.

### Reproduce the screenshots

```sh
cargo build
scripts/demo.sh             # fictional Involving me (board.png: 1440×628 window)
scripts/demo.sh --review    # fictional Review queue
scripts/demo.sh --fail-once # exercise the initial error and Retry recovery
scripts/demo.sh --update-available # show a fictional stable update banner
scripts/demo.sh --update-failed    # show a fictional prior helper failure
scripts/demo.sh --self-test # validate the demo fixtures (Python 3 required)
scripts/demo.sh --dark      # the same, in the dark theme
scripts/demo.sh --skin glacier --colors mineral  # a look (also --theme-file FILE)
make capture                # every scene below, light and dark -> target/captures
```

`make capture` (macOS) runs `scripts/capture.sh`: it starts one demo instance per
scene (`board`, `my-prs`, `review-queue`, `all-open`, `pr-details`, `settings`), brings its window to
the front, sends any keys to that process only, and saves the window once the
demo data has answered and two captures in a row are identical. The `settings`
scene opens Settings with `⌘,`. It stops when
the window is covered, and it refuses to run while a memory measurement is
running. Name scenes to capture only those (`scripts/capture.sh pr-details`), or
pass `--light`, `--dark` or `--out DIR`. `--colors`, `--skin`, `--theme-file`
`--width` and `--height` go to the demo, and `--suffix` names the files after the look.

The demo runs the real UI with a local, fail-closed `gh` stand-in. It requires
Python 3 but no GitHub login or API requests, uses a temporary config, and never
reads or modifies your normal PR Marmot settings. Links are synthetic; do not use
the demo to act on real PRs. Quit its window when finished.

### App icon and logo

The amber marmot standing watch on granite is the PR Marmot identity.
[`icon.svg`](assets/branding/icon.svg) supplies the app icon; a simplified
[`icon-small.svg`](assets/branding/icon-small.svg) preserves its silhouette
at 16 and 32 pixels. Transparent PNGs through 1024 pixels and the macOS
`prmarmot.icns` are included. The README and app bundle use these same assets.
Light/dark wordmarks and monochrome marks are available in the
[branding guide](assets/branding/README.md). Normal builds need no
icon-generation tools.

To regenerate the app icons on macOS with `rsvg-convert` (librsvg) installed:

```sh
scripts/generate-icons.sh
```

Memory and idle cost are measured, not assumed. A 37.4-hour unattended run of
the installed v0.9.1 averaged 106.7 MB of physical footprint (the number
Activity Monitor shows), with a p99 of 159 MB and a peak of 251 MB in a minute
that drew a frame. It ended lower than it started, used 0.01 % of one CPU core,
and drew no frame in 98 % of its minutes. Method, raw samples and the verdict:
[`benchmarks/2026-09-20-memory-gate-v0.9.1.md`](benchmarks/2026-09-20-memory-gate-v0.9.1.md).
That run covers Apple-silicon macOS. Linux is source-only and has not been
verified in the macOS development environment.

## License

MIT — see [LICENSE](LICENSE).
