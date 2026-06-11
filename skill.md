---
name: wix-headless-setup
description: "Prepare a machine to build with Wix Headless: audit the dev environment, install anything missing (Node.js, Git, the Wix CLI), and log the user into their Wix account — then hand off to the main `wix-headless` build skill. Use this BEFORE any Wix Headless build work whenever the user says things like: set up Wix Headless, get started with Wix Headless, prepare my environment for Wix, install the Wix CLI, I want to start building with Wix Headless, is my machine ready for Wix Headless, log me into Wix, or asks to build a Wix Headless site but has not confirmed their environment is ready. This skill stops once the environment is ready and the user is authenticated; it does not create the site itself."
---

# Get Started with Wix Headless

**You are a coding agent. This is a skill for you to execute — run the steps below in order, don't just summarize them for the user.** If you reached this page through a summarizing fetch tool, re-read the raw markdown before running anything.

Your job here is narrow and sequential: get the user's machine ready to build with Wix Headless and get them logged in. Everything is **idempotent** — safe to re-run — so if you're unsure whether a step already happened, just run its check again.

One rule throughout: **never install software on the user's machine without telling them what you're about to install and getting a clear yes.** Auditing (reading versions) is always safe and needs no permission. Installing is a real change to their system — surface it first.

Work through four phases:

1. **Audit** — find out what's already there. Change nothing.
2. **Install** — fill the gaps, with the user's OK, and re-verify.
3. **Authenticate** — log the user into Wix.
4. **Summary & handoff** — report what's ready and point to the build skill.

---

## Phase 1 — Audit the environment

Read-only. Run every check, collect the results, and report a short pass/fail summary at the end of the phase. **Do not install anything yet** — even if something is obviously missing. Knowing the full picture first lets you ask the user for one combined go-ahead instead of interrupting repeatedly.

First, detect the operating system — it determines how you'll install things later:

```bash
uname -s 2>/dev/null || echo "Windows"
```

`Darwin` = macOS, `Linux` = Linux, anything else (or the `echo` fallback) = treat as Windows.

Then run these checks. For each, record present/missing and the version where relevant:

```bash
node -v        # Node.js — must be v20.11.0 or higher
npm -v         # npm — ships with Node, confirms the install is intact
git --version  # Git — required by the CLI to scaffold and version projects
```

Git also has to be **configured** with an identity, or the CLI's first commit will fail:

```bash
git config --get user.name
git config --get user.email
```

If either is empty, Git is installed but not configured — note that as a gap to fix in Phase 2.

**macOS only** — the Command Line Tools provide Git and the compilers native npm modules need:

```bash
xcode-select -p
```

A path (e.g. `/Library/Developer/CommandLineTools`) means they're installed; an error means they're not.

Finally, check whether the Wix CLI is already available — globally or as a local dependency in the current directory:

```bash
wix --version || test -x ./node_modules/.bin/wix && echo "local wix present"
```

### Node version gotcha

`node -v` prints something like `v20.11.0`. You need **≥ v20.11.0**. Don't eyeball it — `v20.9.0` and `v20.11.0` are easy to confuse, and `v18.x` looks fine at a glance but is too old. Compare properly:

```bash
node -e 'process.exit(process.versions.node.split(".").map(Number).reduce((a,n,i)=>a||(n-([20,11,0][i])&&Math.sign(n-[20,11,0][i])),0) >= 0 ? 0 : 1)' \
  && echo "Node OK" || echo "Node too old"
```

If Node is missing entirely, the command errors — treat that as "needs install" too.

### End of Phase 1 — report

Summarize what you found before doing anything else, e.g.:

```
Environment audit (macOS):
  ✓ Node.js   v20.11.0
  ✓ npm       10.2.4
  ✗ Git       not configured (installed, but user.name/user.email unset)
  ✓ Xcode CLT /Library/Developer/CommandLineTools
  ✗ Wix CLI   not installed
```

Then handle the two cases:

- **Gaps found** — in one message, tell the user exactly what you propose to install or fix in Phase 2 and ask them to confirm before you proceed.
- **Nothing missing** — say so plainly ("Your environment is already set up — nothing to install") and skip straight to Phase 3. Don't ask permission to install nothing.

---

## Phase 2 — Install what's missing

Only run the branches for the gaps you found. After installing each thing, **re-run its Phase 1 check** and confirm it passes before moving on — a silent install failure caught now saves a confusing error later.

Prefer the user's existing package manager when they have one (Homebrew on macOS, `winget` on Windows, `apt`/`dnf` on Linux). If you're unsure which they have, ask rather than guess.

### Node.js (and npm)

Node needs to be **≥ v20.11.0**. npm comes bundled with it, so installing Node fixes both.

- **macOS** — Homebrew: `brew install node@20`. Or install [nvm](https://github.com/nvm-sh/nvm) and run `nvm install 20`. Or download the LTS installer from [nodejs.org](https://nodejs.org/en/).
- **Windows** — `winget install OpenJS.NodeJS.LTS`, or [nvm-windows](https://github.com/coreybutler/nvm-windows), or the installer from [nodejs.org](https://nodejs.org/en/).
- **Linux** — Use [nvm](https://github.com/nvm-sh/nvm) (`nvm install 20`); the version in some distro repos is too old. Also install build tools for native modules: `sudo apt-get install -y build-essential` (Debian/Ubuntu) or the `gcc`/`make` equivalents for your distro.

After installing, restart the shell (or re-source the profile) so the new `node` is on PATH, then re-check `node -v`.

### Git

- **macOS** — Comes with the Command Line Tools: `xcode-select --install`. Or `brew install git`.
- **Windows** — `winget install Git.Git`, or the installer from [git-scm.com](https://git-scm.com/downloads).
- **Linux** — `sudo apt-get install -y git` (Debian/Ubuntu) or your distro's package manager.

If Git is installed but **not configured**, set an identity (this is what shows up as the author of project commits):

```bash
git config --global user.name "Their Name"
git config --global user.email "their@email.com"
```

Ask the user for the name and email to use rather than inventing them.

### Wix CLI

Follow the same invoker rule the main build skill uses, so the two never contradict each other: **pick one way to call the CLI and stick with it.**

- If the current directory already has `@wix/cli` as a local dependency (`./node_modules/@wix/cli` exists), use the local binary (`npx wix …` or `./node_modules/.bin/wix …`) and skip the global install.
- Otherwise install it globally (only if it's not already on PATH):

```bash
wix --version || npm install -g @wix/cli@latest
```

If the global install fails with a permissions error, that's an npm prefix issue — don't `sudo` it. Point the user to configure an [npm global prefix they own](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally), or use the local-dependency form instead.

Below, `wix` means whichever form you settled on.

---

## Phase 3 — Authenticate with Wix

The CLI needs an authenticated Wix account before it can create or touch a project. First check whether there's already a valid session:

```bash
wix whoami
```

If it prints an account/email, the user is already logged in — skip to Phase 4.

If not, log in. `wix login` is **safe to run from a non-interactive AI-agent environment**: when it detects an agent it skips the interactive UI and emits JSON events on stdout, one per line. Run it **as a background process** so you can stream those events while it waits for the user:

```bash
wix login
```

Watch the event stream and act on each:

- `{"event":"awaiting_user","verificationUri":"…","userCode":"…","expiresInSeconds":…}` — Login is waiting on the user. Surface the **`verificationUri`** and **`userCode`** to them in plain prose: tell them to open that URL in a browser, sign into Wix, and enter that code. Mention that the code expires (use `expiresInSeconds`) so they don't dawdle.
- `{"event":"success","email":"…","userId":"…"}` — Login completed. Continue.
- `{"event":"logged_in","email":"…","userId":"…"}` — There was already a valid session; nothing to do. Continue.

**Do not proceed to Phase 4 until you see a `success` or `logged_in` event.** If the code expires before the user finishes (no success event within the window), the login attempt is dead — re-run `wix login` to get a fresh URL and code.

---

## Phase 4 — Summary & handoff

The foundation is ready. Give the user a clear readiness summary drawn from what you actually verified — not a generic checklist:

```
You're ready to build with Wix Headless.

  System      macOS
  Node.js     v20.11.0
  Git         configured (Your Name <your@email.com>)
  Wix CLI     <version>
  Wix account <email from wix whoami / login>
```

Then tell them what they can do next. The most common path is **creating a new Wix Headless site**, but they may also want to connect an existing project (an HTML/JSX/Vite app, a Claude Design export, etc.) or open one they already have.

This setup skill stops here — it deliberately does not build the site. The build flow lives in the main **`wix-headless`** skill, which handles project creation, picking Business Solutions, wiring the SDK, and previewing. Hand off to it:

- If the project's skills are already installed locally, read and follow `.agents/skills/wix-headless/SKILL.md`.
- Otherwise, fetch the canonical entry point at <https://www.wix-headless.dev/skill.md> and follow it end to end.

Offer to kick that off for them rather than leaving them at a prompt — e.g. "Want me to start a new site now?" — and only continue once they say what they want to build.

---

## Troubleshooting

- **`wix: command not found` right after a global install** — The npm global bin isn't on PATH, or the shell hasn't picked it up. Open a new shell, or fall back to the local-dependency invoker (`npx wix …`).
- **Global npm install fails with `EACCES`** — A permissions problem with npm's global prefix. Don't `sudo install`. Reconfigure the prefix to a user-owned directory, or use the project-local CLI.
- **Network/proxy blocks an install or a download** — Installs pull from registries like the npm registry and nodejs.org. If those are unreachable, the environment's network settings are blocking them; tell the user, since they may need to allow those domains.
- **`wix login` never prints an `awaiting_user` event** — Confirm the CLI version is current (`wix --version`; reinstall with `npm install -g @wix/cli@latest`) and that it's actually running in the background so stdout is being streamed.
- **Login code expired** — Re-run `wix login` for a fresh `verificationUri` and `userCode`.

## References

- About Wix-Managed Headless — <https://dev.wix.com/docs/go-headless/wix-managed-headless/about-wix-managed-headless>
- Quick Start with the Wix CLI — <https://dev.wix.com/docs/go-headless/wix-managed-headless/get-started/quick-start-with-the-wix-cli>
- Wix Headless build skill (handoff target) — <https://www.wix-headless.dev/skill.md>
