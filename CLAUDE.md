# CLAUDE.md

## Overview
Phenocheck is a Manifest V3 Chrome extension that shows estimated human phenotypes
for X.com (Twitter) users based on their declared location. No build step: plain
JS/CSS loaded directly by the browser.

## Commands
- No package manager, build, lint, or test tooling exists (no `package.json`); CI validates
  `manifest.json` and runs `node --check` on every JS file.
- Load locally: open `chrome://extensions`, enable Developer mode, "Load unpacked",
  select the repo root.
- Quick syntax check: `node --check <file>.js` (used by the Claude hooks below).
- Validate the manifest: `node -e "JSON.parse(require('fs').readFileSync('manifest.json'))"`.

## Architecture
- `manifest.json` — MV3 manifest: permissions, content scripts, icons.
- `background.js` — service worker.
- `content.js` / `content.css` — injected into x.com / twitter.com pages.
- `data/data.js` — phenotype/location dataset loaded before `content.js`.
- `images/` — icons and phenotype images (including `images/phenotypes/custom/`).
- See `docs/` for anything deeper than this overview.

## Conventions
- Plain ES JS (no bundler, no transpiler, no framework). Keep it that way unless asked.
- The `VERSION` file is the source of truth for the version (`MAJOR.MINOR.PATCH`), bumped
  only by `.github/workflows/version.yml`. `release.yml` stamps it into the packaged
  `manifest.json`, so the version in the repo's `manifest.json` is not kept in sync.

## Workflow quirks
- Host is GitHub (`Dasemu/Phenocheck`).

## Deployment
- Not applicable: this is a browser extension loaded unpacked / published to a
  web store, not a deployed web service.

## Gotchas
- There is no linter, formatter, or test runner configured yet. The Stop hook only
  runs `node --check` on the extension's JS files and validates `manifest.json`.
- No environment variables are read by the code today; `.env.example` is a
  placeholder for when that changes.

## Git workflow

```
feat/* ─┐
fix/*  ─┴─► development ──(release PR)──► main
                            hotfix/* ───► main
```

- `main` holds released code; `development` is the integration branch and the default branch.
  Both are protected: no deletion, no force push, no direct commits. Changes land only through
  PRs with green CI.
- New work: branch from `development` as `feat/<topic>` or `fix/<topic>` and open the PR against
  `development`. This also applies to Claude Code worktrees and cloud sessions: never use
  `claude/*` or other prefixes, and never target `main` from a feature branch.
- Urgent production fix: branch from `main` as `hotfix/<topic>` and open the PR against `main`.
  CI merges `main` back into `development` afterwards.
- Release: PR from `development` to `main`, merged with a merge commit (no squash or rebase).
- Head branches are deleted automatically after the merge.
- CI (`.github/workflows/ci.yml`, job `ci`) runs lint, tests and build on every push to every
  branch and on every PR. It must pass before merging.
- Versioning is automatic (`.github/workflows/version.yml`), `X.Y.Z` starting at `1.0.0`:
  a merge into `development` bumps Z; `development` → `main` bumps Y and resets Z; `hotfix/*` →
  `main` bumps Z. Every bump on `main` is tagged `vX.Y.Z`. X is only bumped by hand, in a PR that
  edits the files listed in `.github/version-files`. Never change the version otherwise, and leave
  `version-bot` commits alone.
- Packages: `.github/workflows/release.yml` builds the extension ZIP (`phenocheck-vX.Y.Z.zip`) on every `vX.Y.Z` tag (every merge into `main`) and attaches it to the release.
