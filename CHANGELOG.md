# Changelog

This file is published with a public repository.

It must never contain IP addresses, hostnames, MAC addresses, internal paths, usernames, email addresses, vault IDs, credentials, or pane IDs.

Detailed private notes may go into `CHANGELOG.private.md`. That file is gitignored in a public repository. Do not commit it.

Newest first.

The format is inspired by [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Dates are Europe/Berlin, `YYYY-MM-DD`. This repository does not use Semantic Versioning.
Group bullets under the categories that apply: Added, Changed, Deprecated, Removed, Fixed, Security. Omit empty categories.


Use one heading per change: `## YYYY-MM-DD — title`. Under it, keep only the subsections that have items. End with a Why line.

This file is the public record. There was no earlier changelog in the tree. Older notes below are taken from the commit subjects. They do not repeat example identifiers.

## 2026-12-29 — Round 2: generated Role block, global hook migration, and agent-task form

### Added

- [`.github/ISSUE_TEMPLATE/agent-task.yml`](.github/ISSUE_TEMPLATE/agent-task.yml): structured `exec:` queue issue form.

### Changed

- [`AGENTS.md`](AGENTS.md): switched `## Role` + `### Routing` to generated markers sourced from `grok-bot-stack/docs/herdr-space-map.md`.

### Removed

- `.grok/config.toml`: superseded by the verified global `PreToolUse` hook (`~/.grok/hooks/pre-tool-guard.json` -> `grok-bot-stack/hooks/pre-tool-guard.sh`).

**Why:** Axel approved Round 2 of the agent setup unification on 2026-12-29.

## 2026-12-29 — Shared agent rulebook and permission guard

### Added

- [`.grok/config.toml`](.grok/config.toml): `[permission] deny` rules mirroring the shared hard limits (power actions, smart plugs, force-push, and reading `.env`).

### Changed

- [`AGENTS.md`](AGENTS.md): added `### Routing` under `## Role` with the network-reach split and link to [`grok-bot-stack/docs/agent-rules.md`](https://github.com/axelquack/grok-bot-stack/blob/master/docs/agent-rules.md).

**Why:** Axel approved unifying Grok Build, Grok Bot, and Herdr rules on 2026-12-29.

## 2026-11-24 - Changelog house style

### Changed

- Tightened the changelog header to the date-based Keep a Changelog 1.1.0 profile: Europe/Berlin dates, standard categories, and no Semantic Versioning.

**Why:** Axel approved this house style for the public, non-fork project repositories on 2026-11-24.

## 2026-11-15 — Secrets hygiene

### Added

- AGENTS.md: a Secrets hygiene section. Never print secret values in diagnostics, logs, transcripts or chat. Give jobs only the keys they need, at start time. If a value is printed, stop, do not repeat it, and report the variable name and where it appeared to Sven (security). Treat the key as exposed. Rotation is Axel's decision.

**Why:** requested by Sven (security). Docs-only; Axel merges this pull request.

## 2026-11-14 — Documentation rule

### Changed

- AGENTS.md: the Documentation, commit & push section now says changes are documented in this repo's own files (not memory notes or chat), staged by explicit path, and that force-pushes need Axel.

**Why:** standing rule from Axel (2026-11-14) for every Grok Bot and Herdr agent.


## 2026-11-13 — Dependabot alerts

### Added

- `SECURITY.md` records that Dependabot alerts and automatic security updates are enabled on this repository as of 2026-11-13.

**Why:** `SECURITY.md` is the record of which GitHub dependency protections are on.

## 2026-11-13 — Dependabot for GitHub Actions

### Added

- `.github/dependabot.yml` checks the `github-actions` ecosystem in `/` once a week. Minor and patch updates are one grouped pull request. Major updates stay separate.

**Why:** The workflow pins actions to a commit. A weekly check is how those pins move to a newer release without a floating tag.

## 2026-11-13 — Pin the gitleaks workflow

### Changed

- `.github/workflows/gitleaks.yml` pins `actions/checkout` to `d23441a48e516b6c34aea4fa41551a30e30af803` (`v6.1.0`) and `gitleaks/gitleaks-action` to `e0c47f4f8be36e29cdc102c57e68cb5cbf0e8d1e` (`v3.0.0`). Those commits are the `v6` and `v3` tags resolved on 2026-11-13.
- The workflow token is `contents: read`. The scan job also has `pull-requests: write`, which the action uses to list pull-request commits and to write a review comment when it finds a leak. `security-events: write` is not granted: v3 uploads `results.sarif` as a workflow artifact and does not call the code scanning API.
- The job stops after 10 minutes. A new run on the same workflow and ref cancels the in-progress scan.

**Why:** A floating action tag can move to another commit. A pinned SHA and a job token limited to the calls the scanner makes keep the secret scan from gaining extra repository access.

## 2026-11-13 — Work tracking rule

### Changed

- AGENTS.md has a Work tracking section: open work goes on the owner's GitHub Project board, not into new TODO.md items.

**Why:** one board for all open work (Axel, 2026-11-13).

## 2026-11-13 — History rewrite noted

### Security

- History rewritten to remove example IDs from earlier commits; commit hashes before this date changed. Branch protection on main is unchanged.

**Why:** Clones and links from before this date no longer match the public history. The protection rule on `main` is the same as before the rewrite.

## 2026-11-13 — plutil requirement

### Changed

- README lists plutil as a requirement for .webloc import, based on #1 by @webbrain-one.

**Why:** `raindrop_importer.py` calls `plutil` when it reads a folder of Safari `.webloc` files. The requirements list did not say so.

## 2026-11-13 — Public repo standard

### Added

- The repo-standard file set: `AGENTS.md` skeleton, `CLAUDE.md` symlink, `ROADMAP.md`, `TODO.md`, `BUGFIXES.md`, `SECURITY.md`, `justfile`, `just/code.just`, `.githooks/pre-commit`, `scripts/check-secrets.sh`, `scripts/lint.sh`, `scripts/docs-index.sh`, `scripts/repo-audit.sh`, `.gitleaks.toml`, `.github/workflows/gitleaks.yml`, and `docs/README.md`.
- Public gitignore rules so `HANDOFF.md` and `CHANGELOG.private.md` stay untracked. The existing `secrets/` ignore stays.
- `BUGFIXES.md` records the lasting API limits (`BF-001` through `BF-007`) that the README already described.

### Changed

- `LICENSE` is PolyForm Noncommercial 1.0.0. Versions published before this commit remain available under Apache-2.0. Axel is the sole contributor.
- `README.md` follows the repo-standard layout and keeps the script guide. Example collection ids in the README and in `raindrop_utils.py` comments are placeholders.
- `AGENTS.md` follows the skeleton and keeps the standing documentation rule. The Herdr agent line is Signe (Bookmarks) · Raindrop bulk scripts.
- `.env.example` still names `RAINDROP_TOKEN` and leaves the value empty.
- Nothing was folded from `IDEAS.md`, `CLAUDE.md`, `docs/roadmap.md`, or `PLAN.md`. Those files were not in the tree. `CLAUDE.md` is a new symlink to `AGENTS.md`. No session notes were moved.

### Security

- Branch protection on main (set by Shepherd on GitHub): pull request required (0 approvals, administrators included), force-push and deletion blocked. From now on changes reach the default branch through a pull request.
- `pre-commit` runs `scripts/check-secrets.sh --staged` after `just setup`.
- GitHub Actions runs gitleaks on push and pull_request.

**Why:** This public repository needs an explicit license, a secret check, and a file map before further edits.

## 2026-11-12 — Documentation, commit, and push

### Added

- The standing rule in `AGENTS.md` for documenting a change, secret-checking the staged diff, and pushing the existing remote only after that check.

**Why:** Agents working in this repo share one secret check before commit and push.

## 2026-04-06 — Bookmark scripts

### Added

- `raindrop_utils.py`, `raindrop_importer.py`, and `raindrop_cleanup.py`.
- `README.md`, `.gitignore`, and `.env.example` (the setting name only).

### Changed

- `update_bookmarks` sends a full tag replacement through REST and splits a combined remove-plus-add into two MCP calls.
- The README records the API limits and links the upstream issue numbers.

**Why:** Import bookmarks, then clean and retag them from the command line, without a third-party Python package.
