---
name: oss-contributor
description: |
  Systematic workflow for discovering, pre-flight vetting, developing, verifying,
  and submitting open-source pull requests (PRs) via Git and GitHub CLI (gh).
  Prevents duplicate PRs, wasted compute on untriaged issues, AI-styled code/descriptions,
  and violated contributor policies.
license: MIT
metadata:
  version: "1.0.0"
---

# Open-Source Contributor Workflow

Use this runbook when contributing to public third-party repositories, fixing open issues, or preparing upstream Pull Requests (PRs).

## 1. Pre-Flight Vetting (Zero-Waste Gate)

Run every check via `gh` CLI **before** cloning a repository, creating a branch, or writing code. If any fatal gate fails, **stop immediately** and move to the next issue.

1. **Upstream PR Collision & Rejection Check (Fatal Gate):**
   Search across `--state all` for both open competing PRs and previously closed/rejected attempts:
   ```bash
   gh pr list --repo <owner>/<repo> --state all --search "<issue_number>" --json number,title,author,state,headRefName
   gh pr list --repo <owner>/<repo> --state all --search "<keywords>" --json number,title,author,state
   ```
   **Hard stop:** If any open PR already addresses the issue, or a previous PR for it was closed/rejected by maintainers, abort immediately.

2. **Repository Policy & Permission Gate:**
   Verify the repository is active, unarchived, and accepts external fork PRs:
   ```bash
   gh api repos/<owner>/<repo> --jq '{archived: .archived, disabled: .disabled, is_template: .is_template, policy: .pull_request_creation_policy}'
   ```
   Abort if archived, disabled, or set to `collaborators_only`.

3. **Assignment, Claims & Maintainer Triage Check (Fatal Gate):**
   ```bash
   gh issue view <issue_number> --repo <owner>/<repo> --json author,assignees,labels,state,comments
   ```
   - Abort if `assignees` is non-empty or someone commented recently saying they are working on a PR.
   - Only target issues opened by a maintainer/collaborator or explicitly triaged/labeled (`bug`, `help wanted`, `good first issue`) or approved in comments.

4. **Contributor & AI Policy Check:**
   Read `CONTRIBUTING.md`, `AI_POLICY.md` (if present), `CODE_OF_CONDUCT.md`, and `README.md`. Follow any automated-tooling, disclosure, or duplicate-PR rules strictly.

5. **Concurrency Cap (Max 1 Active PR per Repo):**
   ```bash
   gh pr list --repo <owner>/<repo> --author <github-handle> --state open
   ```
   If you already have an open PR on that repository, park any new work there until it closes or merges.

## 2. Environment & Identity Hygiene

- Confirm `gh auth status` matches the contributor's primary GitHub handle.
- Confirm local Git identity (`git config user.name` and `git config user.email`) matches the contributor's intended commit identity.
- Keep `origin` pointed at the fork (`<github-handle>/<repo>`) and `upstream` pointed at the canonical repository (`<owner>/<repo>`).
- Branch cleanly from `upstream/<default-branch>`:
  ```bash
  git checkout -b fix/<descriptive-name>
  ```

## 3. Minimal, Idiomatic Changes

- Match the target codebase's conventions, naming, and types.
- Keep diffs surgical (solve only the scoped issue — no unrelated refactoring or formatting churn).
- Avoid narrating obvious code in comments; explain only non-obvious domain logic, invariants, or edge cases.
- Reuse existing repo helpers instead of inventing new abstractions or dependencies.

## 4. Verification & Low-Overhead Testing

- Prefer targeted unit tests (`pytest`, `vitest`, `go test`, etc.) over full monolithic builds when iterating on constrained hardware.
- Run the repo's relevant linters, typechecks, and `git diff --check` before preparing the PR.
- Inspect recently merged PRs (`gh pr list --state merged --limit 4`) to match exact title, commit, and body conventions.

## 5. Humanized PR Descriptions & Template Integrity

- Write plainly as the developer who built and tested the patch (`I noticed...`, `Tested on...`).
- Avoid AI filler phrases ("delighted to contribute", "robust solution", "comprehensive refactoring", "seamlessly handles", "meticulously tested").
- **Never rewrite checklist text in `PULL_REQUEST_TEMPLATE.md`.** Toggle only `- [ ]` → `- [x]`; keep bullet wording verbatim.
- Record concrete verification details: OS, runtime version, exact test commands run, and any checks that could not be run.

## 6. Pre-PR Approval Gate

Before running `gh pr create`:
1. Check `git status`, `git diff --stat`, and `git log -1 --format=fuller`.
2. Present the exact proposed PR title, body, changed files, and verification results for operator approval.
3. Submit from a body file (`--body-file`) and verify the PR links cleanly to the target issue (`Fixes #<id>` or `Part of #<id>`).
