# create-prettyrocket-app

A starter kit for personal web apps: Vite + React + TypeScript + MUI, deployed to GitHub Pages.

## How this works

This repo is a **generator**, not an app you build in. It has two parts:

- **`template/`**: a complete, working starter app. It's the thing that gets copied.
- **`index.js`**: a small command-line tool (CLI) that copies `template/` into a new folder,
  names it, installs packages, makes the first git commit, and optionally sets up GitHub.

Each new app is a separate folder and repo with its own copy of the code. After it's created it
has no connection to this repo.

```
create-prettyrocket-app/        ← this repo: you maintain the starter here
├─ index.js                     ← the CLI
└─ template/                    ← the starter app that gets copied

my-new-app/                     ← what the CLI creates: you build your app here
```

## Making a new app

From the folder where you keep projects:

```sh
npm create prettyrocket-app@latest my-app
```

`npm create prettyrocket-app` downloads and runs the `create-prettyrocket-app` package. It asks for
an app title and whether to create a GitHub repo, then:

1. Copies `template/` to `my-app/` and fills in the name and title.
2. Runs `npm install`, taking only package versions published at least 3 days ago (the same
   cooldown Dependabot uses), so a just-published bad release can't land in a new app. If the
   template needs a newer version than that, it installs anyway and warns.
3. Runs `git init` and makes an initial commit. If the folder is an empty repo you already
   cloned, it commits into that instead and skips the GitHub step.
4. If you say yes (and the GitHub CLI `gh` is logged in), it creates a **public** GitHub repo
   (Pages on a free plan needs one), then asks separately about each extra (all default to yes):
   - **GitHub Pages:** enabled before the push, so the first deploy starts right away; the site
     appears at `https://<user>.github.io/my-app/`.
   - **Dependabot security updates.**
   - **Protecting `main`:** two rulesets, so nobody can delete or force-push it, and changes from
     anyone but you need a PR that passes CI.

Then `cd my-app && npm run dev`, and see `my-app/README.md` for how the app is put together.

To try local changes before publishing them, run the CLI straight from a clone of this repo
(after `npm install` there):

```sh
node path/to/create-prettyrocket-app/index.js my-app
```

Or run `npm link` once inside this repo; after that, `create-prettyrocket-app my-app` works from
any folder and always uses your local copy.

Requirements: Node 24 or newer, git, and (for the GitHub step) the [GitHub CLI](https://cli.github.com/)
logged in with `gh auth login`.

### Options

Add options after `--` when using `npm create` (no `--` needed with `node index.js`):

```sh
npm create prettyrocket-app@latest my-app -- --title "My App" --github
```

| Option            | Effect                                                          |
| ----------------- | --------------------------------------------------------------- |
| `--title <title>` | App title (default: from the directory name)                    |
| `--no-install`    | Skip `npm install` (and the GitHub step: CI needs the lockfile) |
| `--no-git`        | Skip `git init` and the initial commit                          |
| `--github`        | Create the GitHub repo with all the extras, without asking      |
| `--no-github`     | Skip the GitHub step                                            |
| `--no-pages`      | With GitHub: don't enable Pages (the deploy job will fail)      |
| `--no-dependabot` | With GitHub: don't enable Dependabot security updates           |
| `--no-protect`    | With GitHub: don't add the rulesets to `main`                   |
| `-y`, `--yes`     | Accept defaults; skips GitHub unless `--github` is given        |

## What's in a new app

React 19, MUI with light/dark mode, React Router, TanStack Query, a `useLocalStorage` hook, Vitest +
Testing Library, ESLint + Prettier, a GitHub Pages CI/deploy workflow, and grouped Dependabot
updates. See [`template/README.md`](template/README.md), which becomes each app's README.

## Maintaining the template

### Changing the starter

`template/` is a normal app, so you can work on it directly:

```sh
cd template
npm install
npm run dev     # plus npm test, npm run lint, etc.
```

Then try the real flow by generating a throwaway app:

```sh
node index.js ../scratch-app --yes --no-github
```

Things to know:

- **`template/_gitignore`** is the new app's `.gitignore`. npm drops files named `.gitignore`
  when publishing, so the CLI renames it on copy. Edit `_gitignore`, not a `.gitignore`.
- **`template/package-lock.json`** is committed so CI and Dependabot have exact versions, but it
  isn't published. Each new app resolves the newest versions allowed by the template's ranges
  on the day it's created.
- **Formatting:** the root and `template/` each have a Prettier config. Run `npm run format` in
  whichever you changed.

### Keeping dependencies current

Dependabot opens weekly PRs against `template/`, grouped the same way new apps get them.
Merge the green ones, and do major version bumps by hand (`npm install <pkg>@latest` in
`template/`, then fix whatever breaks). Then publish (below), because **nothing reaches new apps
until you publish**.

There are two Dependabot configs: `.github/dependabot.yml` (this repo) and
`template/.github/dependabot.yml` (copied into each app). Keep their template groups in sync.

**Apps you already created don't get template updates.** Each app is its own copy, so port
changes to it by hand if you want them there.

### CI

`.github/workflows/smoke.yml` runs on Ubuntu and Windows on every PR, every push to `main`,
weekly, and before each release:

1. Checks `template/` with its locked versions (lint, format, tests, build).
2. Generates a fresh app with the CLI, the same way you would, and checks that too. The fresh
   app resolves the newest versions, so the weekly run tells you when an upstream release breaks
   new apps even if nothing here changed.
3. Scaffolds into an existing empty repo.

It doesn't exercise the GitHub step (creating the repo, Pages, Dependabot, rulesets), so try
that by hand after changing it.

### Publishing

First, bump the version in a pull request:

```sh
git switch main
git pull
git switch -c release
npm version patch --no-git-tag-version   # patch for fixes, minor for template changes, major for breaking CLI changes
git commit -am "Release the next version"
git push -u origin release
gh pr create --fill
```

Once it's merged, tag the updated `main` and push the tag, replacing `0.1.1` with the new version:

```sh
git switch main
git pull
git tag -a v0.1.1 -m v0.1.1
git push origin v0.1.1
```

Pushing the tag runs
`.github/workflows/release.yml`, which checks that the tag matches `package.json` and is on
`main`, runs the smoke test, and **stages** the package on npm. Nobody can install it yet: open
**Staged Packages** on [npmjs.com](https://www.npmjs.com/), review it, and click **Approve**
(npm asks for your 2FA).

The release fails if the template requires a version published in the last 3 days (usually after
a manual bump). Once the 3 days have passed, re-run the failed jobs from the Actions tab.

#### One-time setup

The workflow signs in to npm through [trusted publishing](https://docs.npmjs.com/trusted-publishers/),
so there's no token to store. On npmjs.com, open the package's **Settings → Trusted
publishing**, choose **GitHub Actions**, and enter (all case-sensitive):

| Field                | Value                                |
| -------------------- | ------------------------------------ |
| Organization or user | `prettyrocket`                       |
| Repository           | `create-prettyrocket-app`            |
| Workflow filename    | `release.yml`                        |
| Environment name     | leave empty                          |
| Allowed actions      | only `npm stage publish` (always on) |

A new connection **expires unless it publishes successfully within 2 days**, so set it up when
you're about to release. If it expires, delete it and add it again. npm doesn't check these
values when you save them; a typo only shows up as a failed release.

### Commit style

Changes reach `main` through a pull request whose smoke test passed; its rulesets block direct
pushes and force-pushes. Keep each commit to one area (lint/format, theme, routing, data,
deploy, CLI, …).
