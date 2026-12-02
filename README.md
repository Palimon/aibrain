# aibrain

A setup for AI agent tools on [Omarchy](https://omarchy.org), the same on every computer you own, on Ubuntu for a computer without Omarchy, such as a headless server, and on Windows 11. It isn't tied to one tool: today it configures Claude Code, Codex and Grok, and adding another tool means adding a few links. One script, `bootstrap.sh`, brings a computer from any state to the full setup, and running it again changes nothing.

What it gives you:

- **One set of instructions and skills** for every agent tool, linked from a repo, so a change reaches every tool and every computer.
- **Secrets through a 1Password service account** limited to one vault. Agents read keys with `op read` and never see more than that vault.
- **Long Claude Code sessions that keep their memory.** Hooks compact a session only at a natural break and keep every prompt, reply and subagent report on disk (see [Long sessions](#long-sessions)).
- **Opus at medium effort as the fixed default,** with per-task model picks that never stick (see [Model and effort](#model-and-effort)).
- **Subagents in two kinds:** contractors that work until done, on a 5-minute cache, and employees for work with pauses, on a 1-hour cache, some with a kit on disk; one type per model, with the effort set per spawn; the research behind each choice is in `study/` (see [Subagents](#subagents)).
- **Your computers joined up:** GitHub, SSH with one key, Tailscale, and an OS agent on a hotkey.
- **A privacy guard** that keeps personal details out of this public repo (see [Privacy guard](#privacy-guard)).

## Two repos

| Repo | Folder | Holds |
|---|---|---|
| aibrain, this one, public | `~/Projects/aibrain` | The engine: `bootstrap.sh`, tool settings and hooks, skills, scripts, tests, research, and `personal.example/` |
| Your personal layer, private | `~/Projects/aibrain-personal` | What's yours: `config.sh`, your instructions for every agent, SSH shortcuts, the privacy denylist, your open work |

`bootstrap.sh` keeps both up to date and links the agent tools to them. See [Your personal layer](#your-personal-layer).

## Set up a computer

This works on any Omarchy computer, freshly installed or already in use, on Ubuntu (see [On Ubuntu](#on-ubuntu)) and on Windows 11 (see [On Windows](#on-windows)). Running it again later is safe. It brings the computer up to date and changes nothing that's already right.

### Before the first computer

1. **A vault for agents.** In 1Password, create a vault named `aiagents` and a service account with read and write access to it and nothing else (Developer > Service Accounts). Keep the service account's token in an item in your own vault, so you can copy it on each new computer.
2. **Items the script reads**, in `aiagents`, each an API Credential item with the value in its credential field:
   - "GitHub Agent": a fine-grained GitHub token for your account with access to all repositories (Contents, Administration, Issues, Secrets and Variables read and write). Issues write access lets bootstrap provision configured issue labels. The script warns two weeks before it expires.
   - "Tailscale auth key", optional: a Reusable key from the Tailscale admin console (Settings > Keys), so computers join your tailnet without a browser login. It lasts at most 90 days.
3. **Your personal layer,** optional for the first run: a private repo named `aibrain-personal` on your GitHub account, with the contents of `personal.example/` filled in. Without one, the first run copies the template to `~/Projects/aibrain-personal` for you to fill in and push.

### On each computer

1. Open the service account's token item in 1Password in the browser.
2. Open [`bootstrap.sh`](bootstrap.sh) on GitHub and click **Copy raw file**.
3. Open a terminal (Super+Return) and type:

       bash <(wl-paste)

Answer what it asks. Depending on what the computer already has, that's some of:

1. **Your password**, for the last time. The script makes sudo passwordless, so agents can change the system without asking.
2. **Light or full.** Light sets up the agent tools. Full also clones every repo on your GitHub account into `~/Projects`. The answer is saved, so it's only asked once. To switch a computer later, run `AIBRAIN_SETUP=full ~/Projects/aibrain/bootstrap.sh`.
3. **The aiagent token.** Copy it from the 1Password tab, paste it, and press Enter. The terminal doesn't show what you paste.
4. **New computer or existing?** For one you're setting up again after a reinstall, answer existing and pick it from the list; it gets its settings back. For a new one, give it a name. It's asked once (see "Computers").
5. **The Tailscale login.** The terminal shows a login.tailscale.com link. Open it and sign in. This is skipped when the vault has a "Tailscale auth key" item.
6. **The Claude login.** A browser page opens. Sign in with your claude.ai account.

It ends with "aibrain setup complete." Open a new terminal and start your agent, for example `claude`, or press Ctrl+Super+Shift+A for the OS agent. Codex asks you to log in the first time you run `codex`.

### On Ubuntu

The same script runs on Ubuntu; 24.04 is the version the tests cover. The differences:

- **Start it over SSH** or on the computer's console, since a server has no clipboard: `bash <(curl -fsSL <raw URL of bootstrap.sh>)`. The questions are the same.
- **Authorize your key first,** or the SSH start above can't log in: a new server trusts no key. On a computer that already has your fleet key, print it with `cat ~/.ssh/aibrain_fleet.pub`. Then `ssh <new server>` (its IP if the name doesn't resolve yet), type `yes` for its host key, enter the login password, and paste this line with your key in place of the placeholder, then `exit`: `umask 077; mkdir -p ~/.ssh && echo 'ssh-ed25519 AAAA… you@host' >> ~/.ssh/authorized_keys`. The key works from then on, with no more password; once bootstrap has run and your layer's `ssh/authorized_keys` lists the key, it's managed for you (below).
- **Packages come from apt.** Ubuntu's own repos supply the basics Omarchy ships with (curl, gpg, git, jq, Python), and the vendors' apt repos supply the 1Password CLI, mise and Tailscale. Codex comes through mise; Omarchy installs it itself.
- **There's no desktop,** so the Omarchy pieces are left out: the Hyprland keys, Taildrop receiving, the bar widget and the web app. A `.bashrc` block puts mise's tools and `~/.local/bin` on the PATH, which Omarchy does by itself.
- **The SSH server** is Ubuntu's `ssh.service`, or `ssh.socket` when that starts it, as on a fresh 24.04. Nothing sets up a firewall.
- **In WSL** (`WSL_DISTRO_NAME` is set), the SSH server and Tailscale are left to Windows, whose network the distro shares or sits behind: a distro's own sshd can't take port 22 from Windows's, and Windows's Tailscale already carries the distro's traffic. An SSH server or Tailscale already in the distro stays as it is.

For a server, give the computer `HEADLESS=1`, and `CODEX_ONLY=1` when Codex is its only agent tool (see "Computers").

### On Windows

The same script runs on Windows 11, in Git Bash. Two steps come first, once:

1. **Git for Windows**, which brings Git Bash. In a terminal: `winget install --id Git.Git -e`.
2. **Developer Mode**, so the script can make the links the agent tools read their setup through: Settings > System > Advanced (on older builds, For developers), or open `ms-settings:developers`. Without it, the script stops and says so.

Then open Git Bash from the Start menu, copy `bootstrap.sh` as on any computer, and type `bash <(cat /dev/clipboard)`. The questions are the same, except that the sudo password is a UAC prompt, the last one: in place of passwordless sudo, the script sets UAC to never notify, so administrators elevate without being asked (UAC itself stays on). From then on agents can run it without a terminal too, steps that change the whole computer included. The user must be an administrator. The other differences:

- **Packages come from winget,** per-user where they can: Python 3.13, jq, the 1Password CLI, the GitHub CLI, Tailscale, the Codex CLI and the Claude app, and from the Microsoft Store the ChatGPT app, which has Codex in it too. Codex asks you to log in the first time, as elsewhere. Python gets a `python3.exe`, a copy of its `python.exe`, because the hooks run `python3` and Windows' own `python3` only offers the Store. Claude Code comes from Anthropic's native installer, in `~/.local/bin`, and keeps itself up to date. Claude Code's managed settings are in `C:\Program Files\ClaudeCode`.
- **Checkouts get LF line endings and real links:** git's `core.autocrlf` is off, and the script's checkouts have `core.symlinks` on.
- **Tailscale joins unattended,** so it stays up while nobody is signed in to Windows. There's no operator, and `TS_SHARE_LAN` isn't supported. Without a "Tailscale auth key" item in the vault, the first join waits for a browser sign-in, as elsewhere.
- **The SSH server is Windows' own OpenSSH,** an optional feature. It takes key logins only, with Git Bash as the shell. The logins your personal layer lists (below) are the whole of `C:\ProgramData\ssh\administrators_authorized_keys`, which OpenSSH reads instead of `~/.ssh/authorized_keys` for an administrator. A firewall rule of its own lets SSH in through Tailscale's network adapter only, so this step waits until Tailscale is up.
- **Over SSH, run the script in the foreground,** with no input: `ssh <computer> '~/Projects/aibrain/bootstrap.sh </dev/null'`. When a session closes, Windows' OpenSSH ends every process it started, `nohup` and `&` included, so a run left in the background dies before it writes anything.
- **The `.bashrc` block reaches every Git Bash,** Claude Code's shells included, but not PowerShell.
- **The OS agent has no hotkey on Windows.** Its folder is a project in the ChatGPT app instead. Claude's app has no list of projects to add it to: it shows the folder once a session has run there, so start the first one by choosing the folder in the Code tab.
- **Linux-only tests run in WSL.** The [`wsl`](skills/wsl/SKILL.md) skill's `wsl-run` script runs a checkout's tests in a throwaway clone inside WSL, uncommitted changes included. Bootstrap doesn't install WSL or the tools a test needs.
- **Not on Windows yet:** `CODEX_ONLY` stops the script.

An agent can run it too, as `~/Projects/aibrain/bootstrap.sh`. Without a terminal it can't ask for anything, so it needs `OP_SERVICE_ACCOUNT_TOKEN` set and the 1Password CLI already installed. It sets up light unless the computer has a saved choice or `AIBRAIN_SETUP` is set, and `AIBRAIN_COMPUTER=<name>` tells it which computer it's on.

## Your personal layer

`~/Projects/aibrain-personal` holds everything about you, so this repo can stay public. `personal.example/` is its template:

| Path | What it is |
|---|---|
| `config.sh` | Your values for `bootstrap.sh` on every computer: git identity, the identity for commits to this repo, vault and item names, which repos to clone. Every setting and its default is listed in the template. |
| `computers/<name>/` | What differs on one computer: settings in `config.sh`, and steps of your own in `setup.sh`. See "Computers" below. |
| `setup.sh` | Optional: steps of your own that `bootstrap.sh` runs near the end, before it trusts the repos in `~/Projects`, on every computer |
| `AGENTS.md` | Your instructions for every agent, linked as `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` and `~/.grok/AGENTS.md` |
| `ssh/config` | SSH shortcuts to your computers and servers, included at the top of `~/.ssh/config` |
| `privacy/denylist` | Names, addresses and anything else of yours that must never reach this repo |
| `skills/`, `claude/agents/`, `bin/` | Optional skills, Claude Code agents and scripts of your own, linked like this repo's. One there wins over one here with the same name. |
| `NEXT-STEPS.md` | Your open work on the setup |

The script finds the layer's repo in this order: `AIBRAIN_PERSONAL_REPO` when set (a URL or a path, or `none` for a plain folder), the existing checkout's own remote, then `aibrain-personal` on the GitHub account the script logs in as. It keeps the checkout up to date the same way as this repo's.

### Computers

Every computer has a folder in the personal layer, named after it, for what differs on that computer alone. The script adds the folder for a new computer, commits it and pushes it, so every run applies it again, and so does the first run after a reinstall:

- `computers/<name>/config.sh` sets settings for that computer on top of `config.sh`. Its first line says what the computer is (hardware and the date it was added). Any setting can go there. These usually do: `TS_SHARE_LAN` on the computer that shares your LAN with the tailnet, `TS_ACCEPT_ROUTES=0` on the other computers on that LAN (below), `OS_AGENT_DIRS` on one that keeps the OS agent's memory on another disk, `HYPR_IGNORE_KEY_UNKNOWN` on one whose keyboard needs it, on a server, `HEADLESS` and `CODEX_ONLY` (below), and `PASSWORDLESS_SUDO=0` on one where agents must not get root.
- `computers/<name>/setup.sh` holds steps that no setting covers, such as a kernel module option or a package only that computer needs. The layer's own `setup.sh` does the same for every computer. Both run near the end of each `bootstrap.sh` run, before it trusts the repos in `~/Projects`, so a repo they clone is trusted on the same run. They run with `AIBRAIN`, `PERSONAL`, `COMPUTER` and `BACKUP` set, so like the script, each step must change nothing on a second run. `personal.example/computers/README.md` has examples.

The script saves the computer's name in `~/.config/aibrain/computer` and asks only when that file is missing, as on a fresh install:
- **New or existing?** "Existing" is a computer set up again after a reinstall: pick it from the list of your computers, and it gets its settings back. "New" asks for a name (the hostname by default; lowercase letters, digits and dashes) and adds its folder. The computer's Tailscale name is a good choice.
- `AIBRAIN_COMPUTER=<name>` answers without asking, with an existing name or a new one.
- Without a terminal and without a name, the script uses the hostname, saves nothing, adds no folder, and warns, so a later run in a terminal still asks.

Two settings shape a computer that isn't a desktop:

- `HEADLESS=1`: the computer has no desktop. The script leaves out the Hyprland keys (the OS agent's hotkey and `HYPR_IGNORE_KEY_UNKNOWN`), Taildrop receiving, the bar widget and the Tailscale web app. On Ubuntu these are left out anyway, since they're Omarchy's; the setting records that the computer is a server.
- `CODEX_ONLY=1`: Codex is the only agent tool. The script doesn't install Claude Code, its managed settings, its hook checks, its login or its folder trust, and removes a Claude Code that mise installed and the managed settings file. Off Omarchy, it installs Codex through mise once; a version pinned later with `mise use -g codex@<version>` stays. The links for every tool stay, so other tools keep the instructions and skills.

`PASSWORDLESS_SUDO=0` keeps sudo asking for the password: the script installs no `NOPASSWD` line, and removes the one it installed before. Its steps that need sudo then run only in a terminal, where someone types the password; without one they warn or stop, as on a computer where sudo isn't set up yet. The computer's root setup runs as root some other way, such as over SSH with the password.

A computer accepts the routes that other computers share with the tailnet, unless it shares a LAN itself (`TS_SHARE_LAN`). On a LAN that another computer shares, set `TS_ACCEPT_ROUTES=0`. Otherwise, on Linux, the shared route to that LAN wins over the computer's own, so its traffic to the LAN, replies included, goes into the tailnet, and computers on the LAN can't reach it, not even over SSH. The setting applies from the first join on.

When Tailscale isn't set up yet, the computer joins under its name. To get a reinstalled computer's old name back in Tailscale, remove the old machine in the admin console before that run.

When an agent fixes something on one computer, the fix goes in that computer's folder: as a setting if the engine has one, otherwise as a step in its `setup.sh`. A fix that would help other people belongs in this repo as a setting that's off by default, like `HYPR_IGNORE_KEY_UNKNOWN`.

## Privacy guard

This repo is public, so nothing personal may enter it, and a guard checks every change:

- `privacy/scan.py` flags email addresses, tokens and private keys, home folders with a user name, tailnet names, and private or Tailscale IP addresses, plus every entry in your layer's `privacy/denylist`. `privacy/allow` lists the few generic matches that are fine to publish, such as noreply addresses; it can't loosen the denylist. If the personal layer exists but its denylist is missing, every scan fails.
- Git hooks in `.githooks/`, which the script turns on in your checkout (`core.hooksPath`), run it on each commit (files, file names, identity, message) and each push (every commit, tag and file sent, which catches anything committed with `--no-verify`).
- `.github/workflows/privacy.yml` runs it on GitHub for every push, with the denylist from the repo's `AIBRAIN_DENYLIST` secret, which the script keeps in step with your layer. Its logs name the rule that matched, never the text.
- A Claude Code hook, `claude/hooks/privacy-guard.py`, refuses git commands that would skip the hooks in this repo.
- Commits here carry your GitHub login and its noreply address, not your own email, unless `config.sh` sets `PUBLIC_GIT_NAME` and `PUBLIC_GIT_EMAIL`. Edit from a checkout, not in GitHub's web editor: GitHub records a web edit under its own committer address, which the scan rejects, and taking the commit back out of the history means a force-push.

To check by hand: `python3 -I privacy/scan.py tree` for the files, `python3 -I privacy/scan.py history` for every commit.

## What's in the repo

| Path | What it is | Linked to |
|---|---|---|
| `bootstrap.sh` | The setup script | Nothing; run it |
| `skills/` | Skills, one folder each | `~/.agents/skills`, `~/.claude/skills`, `~/.codex/skills`, `~/.grok/skills`, `~/.pi/agent/skills`, `~/.hermes/skills`, and existing Hermes profiles |
| `claude/` | Claude Code's own config | `~/.claude/settings.json`, `~/.claude/keybindings.json` |
| `claude/agents/` | Claude Code subagent definitions for every project: the contractors and the general employees (see [Subagents](#subagents)) | `~/.claude/agents`, one link per file |
| `claude/managed-settings.json` | Claude Code's default model and effort, Opus at medium | Copied to `/etc/claude-code/managed-settings.json` |
| `claude/hooks/` | Claude Code hooks: `session-state.py` (see [Long sessions](#long-sessions)), `agent-cache.py` (see [Subagents](#subagents)), `op-budget.py` (see [1Password read budget](#1password-read-budget)), `sign-in-handoff.py` (see [Sign-ins on other computers](#sign-ins-on-other-computers)) and `privacy-guard.py` (see [Privacy guard](#privacy-guard)) | Run from the repo by `claude/settings.json` |
| `bin/` | Helper scripts | `~/.local/bin` |
| `privacy/`, `.githooks/`, `.github/workflows/` | The privacy guard | `.githooks/` through `core.hooksPath` |
| `personal.example/` | The template for your personal layer | Copied once, when you have none |
| `study/` | Research notes, one folder per topic | Nothing |
| `.claude/agents/employee-aibrain.md`, `agents/employee-aibrain/` | The aibrain setup employee: its definition and its kit (see `skills/employees/`) | Nothing; Claude Code reads project agents from the repo |
| `tests/` | Tests for the script and the hooks | Nothing |

Because these are links, editing a file in either place changes the same file. When a tool saves its own settings, the change shows in `git status` here. Commit it if every computer should get it, except model and effort picks (see [Model and effort](#model-and-effort)).

### Selected upstream skills

The selected engineering and productivity skills from `mattpocock/skills` are committed under `skills/`, with their dependencies, reference files and Codex picker metadata. Bootstrap links the complete folders into each tool's skill directory, including on an existing installation. There is no upstream plugin or automatic update to install.

See [skills/UPSTREAM.md](skills/UPSTREAM.md) for the pinned source revision, dependency list, local changes, update procedure and per-project configuration needed before using the issue-tracker skills. The copyright and MIT license are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Anthropic's [`webapp-testing`](skills/webapp-testing/SKILL.md) is also included, with its server helper, examples and Apache 2.0 license. Bootstrap links its complete folder into the same skill directories and existing Hermes profiles. Running its browser examples requires Python Playwright and Chromium in the test environment; installing the skill does not install those dependencies.

The local [`apply-learnings`](skills/apply-learnings/SKILL.md) skill turns retrospective findings and recurring agent corrections into fixes. It prefers changes to code, constraints, executable workflows, checks and blocking gates before hooks or prose. `retro` presents its findings and asks whether to run `/apply-learnings`; it does not apply them automatically. Both skills are linked into every skill directory listed above. Loading the skills does not guarantee compliance, and the skill requires verification of each implemented check or gate.

The setup skill writes each project's tracker, label and domain configuration under `docs/agents/`. On every run, bootstrap synchronizes GitHub labels for checkouts directly under `~/Projects/` that have a `docs/agents/labels.json` manifest. It creates missing labels and repairs configured colors and descriptions, while preserving unrelated labels and existing issues. Projects without a manifest and non-GitHub remotes are skipped. Run `aibrain-labels <project>` to synchronize one checkout, or add `--check` to inspect differences without writing.

## Model and effort

Every new Claude Code session starts on Opus at medium effort. That default lives in `claude/managed-settings.json`, which the script copies to `/etc/claude-code/managed-settings.json`. Claude Code ranks managed settings above everything its pickers save.

To use another model or effort for a task, pick it with `/model` or `/effort` as usual. The pick applies to that session, and the next session starts on Opus at medium again. The pickers still write the pick into `claude/settings.json` (Claude Code doesn't let Enter be remapped to "this session only"), so it can show in `git status`. It's never a setup change: the script puts the committed values back instead of stashing them, and nothing needs committing.

To change the default itself, edit `claude/managed-settings.json` and run the script.

## Long sessions

Claude Code main sessions compact at about 150k tokens, but only at a natural break. Hooks in `claude/settings.json` (all in `claude/hooks/session-state.py`) do this:

- Compaction happens only between turns, after a wait for you or for an agent, and only while the session's state file is newer than its last tool call. Past the hard cap it's allowed anywhere. From 50k under it, a tool call made while the state file is stale asks the session to update it, and asks again after each further 25k. The hard cap is 200k, far below the 1M window of current Opus and Fable models.
- A turn ends with Claude Code's `Stop` event, or with `StopFailure` when an API error ended it; either counts as a break. A tool call counts as work whether it succeeds or fails.
- If a request is refused as too long, the turn ends with "Prompt is too long", and the next turn compacts first, wherever it is. That happens when the context passes the window Claude Code assumes for the model. It assumes 200k for a model with that window, such as Haiku 4.5, and for a model newer than the running Claude Code build; there it refuses at about 177k, before the hard cap. Restart a session after updating Claude Code, so it knows its model.
- Every prompt you type, every answer you give to a question, every reply that ends a turn, and every subagent's full report is saved verbatim.
- In a session that runs subagents or holds over 100k tokens, a turn that used tools can't end until the state file (goal, decisions, next step, files to read first) is updated after the last tool call. The hook asks up to three times a turn. If the session ignores all three, the turn ends and compaction stays blocked.
- The agents and jobs still running at each stop are recorded.
- After a compaction, the prompts, the state file, the agent list and the most recent replies are put back into the context, so the summary isn't the only memory.
- If the hook fails, compaction waits for the hard cap, unless a refusal is the last reply. A manual `/compact` isn't held back.

The files are in `~/.local/state/aibrain/sessions/<session id>/`, readable by you only, because the prompt log keeps whatever you paste. A session's folder is deleted when it's older than Claude Code keeps its transcripts (`cleanupPeriodDays`, 30 days unless you set it). Every bootstrap run makes the folder private again and checks that the hook runs on that computer. A session that was already running when `settings.json` changed gets the hooks at once but keeps its old compaction window (about 967k on Fable and Opus) until it's restarted. A background job doesn't restart when you leave or `/exit` its view, because it runs in a long-lived Claude Code process; give it the new window with `/autocompact 150k`. That command also saves the window into `claude/settings.json` under `modelSettings`; the next bootstrap run puts it back, or discard it with `git checkout claude/settings.json`.

To change the limits: the soft cap is `autoCompactWindow` and the idle threshold is `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` in `claude/settings.json`; the hard cap is `AIBRAIN_COMPACT_HARD_CAP` (200000 unless set), and the other thresholds are constants at the top of the hook. `events.log` in the session's folder logs each compaction the hook allowed or blocked, with the reason and the context size, and each time it asked for a state-file update; `errors.log` holds the hook's own failures. `tests/session-state-test.sh` checks the hook's decisions after a change. The design and its numbers are in `study/workspace/2026-10-subagent-design.md`.

## 1Password read budget

All service accounts of one 1Password account share one daily request limit (1000 a day on a personal or family account), and every `op` call counts against it: `op read` by item name costs 3 requests, by item and vault ID 1. A poll that reads a secret every couple of minutes uses the whole day's budget, and then no computer can read the vault until the window rolls over. `claude/hooks/op-budget.py` refuses a Bash command that calls `op` inside a loop (`for`, `while`, `until`, `watch`, `xargs`), a Monitor command that calls `op` at all, and a command that runs a script file which calls `op` inside a polling loop (a `while` or `until`, or a loop that sleeps), following scripts two levels deep. A `while read` over a list and a `for` over a fixed list inside a script are allowed. Read a secret once, before the loop, or poll something that needs none. `op service-account ratelimit` shows what's left, and costs a request too. `tests/op-budget-test.sh` checks the hook's decisions.

The setup's own reads are kept few. `bootstrap.sh` checks the saved token with `op vault list` on each run, and reads the "GitHub Agent" item only when GitHub refuses the current login or its token expires within two weeks. `tests/bootstrap-test.sh` puts a stub `op` first on the PATH of its host scenarios that answers a repeated read-only call from a cache on tmpfs, so a whole test run reaches 1Password a few times rather than twice per bootstrap run; the Ubuntu container scenarios still read for real.

## Sign-ins on other computers

A device-code or browser sign-in on another computer (`tailscale up`, `gh auth login`, `codex login`, a project's `sign-in.sh`) runs fine over ssh in the background, so the agent starts it, not the user. It sends the output to a file, because a pipe can hold the code line back, reads the address and code from the file, gives the user only those, and does the follow-up itself. `claude/hooks/sign-in-handoff.py` is a Stop hook. If a final message tells the user to run a sign-in command ("On the server, run `sign-in.sh`", "log in as alice and run ...", "until you run ..."), it blocks the stop once and tells the agent to start the sign-in itself. Past-tense lines ("I ran") and a project's `remote-sign-in` command are left alone. On a second stop it lets the message through, so an agent that does need the user (for a password only they have, or a physical step) can say so. `tests/sign-in-handoff-test.sh` checks its decisions.

## Subagents

The research, the cost numbers and every decision so far are in `study/workspace/2026-10-subagent-design.md`. What's in place:

- **Contractor or employee** is chosen by how the session will work with the agent, never by how long the work might take: agents estimate durations in human hours, often far off. A cache stays warm as long as an agent keeps making requests, so what matters is whether the agent will stop and be picked up again after a pause.
- **Contractors** work until they're done and report, with no kit and a 5-minute cache. There's one type per model, in `claude/agents/`: `contractor-haiku`, only for tiny jobs with nothing to decide, and `contractor-sonnet`, neither of which can spawn agents; then `contractor-opus` and `contractor-fable`, which hand wide reading to Haiku or Sonnet gatherers to keep their own context for judgment, and spawn anything else only when the brief allows. The session passes the effort on each spawn, so the Sonnet, Opus and Fable types do the work of the nine model-and-effort types this design started from. `skills/contractors/` tells a session which to pick, which type and effort suit a task, what a brief carries, and when to continue an agent or start a fresh one.
- **Employees** have a 1-hour cache, for work with pauses in it: a back-and-forth with the session, or a job they start and wait for. A waiting employee starts a background waiter and stops, and Claude Code wakes it when the job ends. The general ones are `employee-sonnet`, `employee-opus` and `employee-fable` in `claude/agents/`. A project can also have domain employees, with a definition in its `.claude/agents/employee-<domain>.md` and a kit in `agents/employee-<domain>/`: a charter, curated facts, a log of every episode, and a note per open thread. An instance lasts one task; the kit is what carries over. `skills/employees/` tells a session how to brief, continue or retire them. `employee-aibrain` in this repo is the example.
- **`claude/hooks/agent-cache.py`** keeps either kind from re-writing its cache by accident. A subagent on a 5-minute cache can't block for more than 240 seconds in one call, so it runs a longer command detached and checks on it. A message that would continue an agent whose cache has gone cold, or whose context is past 150k tokens, is held once with the facts: how long it has been idle, its cache lifetime, its context size. Sending again goes through.

## What else the script sets up

- Passwordless sudo for your user, in `/etc/sudoers.d/zz-aibrain`.
- The 1Password CLI, from Omarchy's package repo, or on Ubuntu from 1Password's apt repo.
- Python, which the Claude Code hooks run on, a private `~/.local/state/aibrain/sessions` folder for them, and a check that the session-state hook runs (see [Long sessions](#long-sessions)).
- Claude Code and the GitHub CLI, through mise. A Codex-only computer gets no Claude Code, and off Omarchy it gets Codex through mise.
- The aiagent token in `~/.config/op/aiagent-token`, and a block in `~/.bashrc` that loads it in every shell, including the agents' shells. A launcher sets `AIBRAIN_NO_VAULT=1` to keep the token out of an agent's shells.
- The GitHub CLI logged in with the token stored in the vault, and git using it for github.com.
- git's name and email from `config.sh`, and in this repo the privacy hooks and the public identity.
- On a full setup, every repo on your GitHub account that isn't archived or empty, cloned into `~/Projects/<name>`. A folder that's already there is left alone. Repos in `SKIP_REPOS` are skipped.
- This computer's own SSH key, `~/.ssh/aibrain_fleet`, made on the first run and never copied anywhere, and your layer's SSH shortcuts. The keys this computer accepts are the ones your layer's `ssh/authorized_keys` lists, plus its `computers/<name>/authorized_keys`, each with a `from=` limit; a line without one is refused, and nothing is written. Keys in `ssh/revoked_keys` are taken out. When this computer's key is in no list, not even another computer's `computers/<name>/authorized_keys`, the run says so and prints the line to add; once it's added, run bootstrap on the other computers.
- An SSH server that takes key logins only. ufw keeps it closed to the LAN, and your other computers reach it over Tailscale.
- The OS agent: Ctrl+Super+Shift+A opens Claude Code in bypass mode in the OS agent's folder: the first folder in `OS_AGENT_DIRS` that exists, otherwise `~/osagent`. The folder is the agent's memory for that computer, and a new one starts with a short `AGENTS.md` and an empty `NEXT-STEPS.md`. It's also a project called OS Agent in the ChatGPT app, wherever the Codex CLI is installed.
- Claude Code's and Codex's trust for the OS agent folder and every repo in `~/Projects`, so neither asks before the first session in each.
- Tailscale, set up the way Omarchy's own installer does it. The computer joins your tailnet with routes accepted, you can run `tailscale` without sudo, Taildrop files land in `~/Downloads`, the bar gets a Tailscale widget, and the launcher gets the admin console as a web app. A computer without a desktop gets the first two. On Ubuntu the package comes from Tailscale's apt repo. A computer with `TS_SHARE_LAN` set, in its `computers/<name>/config.sh`, shares that LAN with the tailnet instead of accepting routes, and one with `TS_ACCEPT_ROUTES=0` doesn't accept them either (see "Computers"). When it's first set, approve the route in the admin console: Machines, then the computer, then Edit route settings.
- The Claude Code login.

What it does with what's already there:

- **Files it replaces** are copied to `~/.local/state/aibrain/` first.
- **Edits to either repo that aren't committed** go into a git stash. Get them back with `git -C ~/Projects/aibrain stash pop` (or `aibrain-personal`). Claude Code's session worktrees in `.claude/worktrees/` aren't edits: the script lists that folder in each checkout's `.git/info/exclude`, so they're never stashed.
- **Local commits** stay. The script rebases them onto the latest `main` and reminds you to push them.
- **A folder that isn't a checkout of the right repo** at `~/Projects/aibrain` or `~/Projects/aibrain-personal` is moved to `~/.local/state/aibrain/` and cloned fresh.
- **A token that doesn't work**, saved or pasted, gets asked for again.

## Adding a tool

Put the tool's own config files in a folder named after it, then add lines to the table near the top of `bootstrap.sh`: its instructions file to `INSTRUCTION_FILES`, its skill folder to `SKILL_DIRS`, and its config files to `TOOL_FILES`. Run the script to link them.

## Adding a secret

API keys and other secrets go in the `aiagents` vault, never in a repo. To add one:

1. In 1Password on the web, open the vault and create an **API Credential** item. Name it after the service and its use, such as "DeepSeek Agent". Paste the secret into the credential field. If the key expires, fill in the expiry date too.
2. Tell an agent the item's name and what it's for. The agent connects it to whatever needs it.

Every agent on every computer can read the item right away, so there's nothing to copy between computers.

## If the aiagent token is lost or revoked

In 1Password on the web, go to Developer > Service Accounts and create a new service account with read and write access to the vault. Save its token where you keep the old one. Then run `~/Projects/aibrain/bootstrap.sh` on each computer. It notices the old token no longer works and asks for the new one.

If GitHub rejects the token, put a new GitHub token in the "GitHub Agent" item and run `~/Projects/aibrain/bootstrap.sh`.

## Changing the setup

Any change to the setup goes into `bootstrap.sh` in the same commit, so every computer ends up the same. `AGENTS.md` holds the full rules for agents. `tests/bootstrap-test.sh` tests a change in throwaway homes, and on Windows `tests/bootstrap-windows-test.sh` runs it on the computer itself, twice; `tests/session-state-test.sh` tests the session-state hook, `tests/agent-cache-test.sh` tests the agent-cache hook, `tests/op-budget-test.sh` tests the 1Password budget hook, `tests/sign-in-handoff-test.sh` tests the sign-in handoff hook, `tests/codex-rpc-test.sh` tests how bootstrap talks to `codex app-server`, and `tests/privacy-test.sh` tests the privacy guard.

## Unsupported keyboard reports

Some keyboards send KEY_UNKNOWN reports (XKB code 248), which can stick in Hyprland's pressed-key list and turn into NUL characters in apps such as ChatGPT when focus changes. With `HYPR_IGNORE_KEY_UNKNOWN=1` in the `config.sh` of the computer with that keyboard (`computers/<name>/config.sh`), the script adds a Hyprland binding that consumes these reports before they reach that list. Normal typing is unaffected. It doesn't clear a key that is already stuck.

## License

MIT, in `LICENSE`: use it freely, and keep the copyright notice. Skills from other projects keep their own notices, in `THIRD_PARTY_NOTICES.md`.
