# AGENTS.md

Instructions for agents working in this repository.

## Install and update only through GitHub

This extension is installed into Pi from its GitHub repository, never from this working copy.

- Install: `pi install git:github.com/Ralexxman/pi-antigravity`
- Update: pull the new commit through that same spec, then `/reload` in Pi.

Do not install the extension into Pi directly from a local folder. That covers every local form:

- `pi install ./my-antigravity`, `pi install /absolute/path/to/my-antigravity`
- `pi install file:...`, a `file:` dependency, or a workspace/link entry that points at this tree
- a symlink, junction, or copied directory standing in for the package
- hand-editing the installed copy under `~/.pi/agent/npm/...` instead of releasing

Why: a local install keeps Pi bound to an uncommitted tree. The loaded provider then diverges from what the repository and its changelog describe, `git status` no longer tells anyone what is actually running, and changes reach the running agent without a commit, a version, or a test run behind them.

When a local change must be exercised, do it in this order:

1. Run `npm ci`, `npm run typecheck`, and `npm test` here.
2. Commit and push to the fork's GitHub remote.
3. Install or update from GitHub, then verify in Pi.

Never skip step 2 by pointing Pi at the folder.

## Working rules for this repo

- `origin` points at the upstream project (`Rahularya01/pi-antigravity`). This fork lives at `Ralexxman/pi-antigravity`, so push there (`git remote -v` shows which remote is which) and never rewrite upstream history.

- `npm test` is the gate. It is a chain of `node scripts/run-ts.mjs scripts/*.ts` scripts; a failure stops the chain, so run the remaining scripts individually after a known-bad one.
- `scripts/test-accounts.ts` asserts POSIX `0o600` mode bits and fails on Windows for that reason alone. `scripts/test-web-fetch.ts` fails its temp-directory assertion on some Windows setups. Both are environmental; confirm with `git stash` before blaming a change.
- Use `npm` only to install; the tracked lockfile is `yarn.lock`. `npm install` rewrites it and drops a `package-lock.json`. Restore both with `git checkout -- yarn.lock && rm -f package-lock.json` before committing.
- User-facing changes update `CHANGELOG.md` under `## [Unreleased]` and, when behavior or configuration moves, `README.md`.
- A new branch of behavior needs a test in the matching `scripts/test-*.ts` file, asserting what a caller can observe, not internals.
