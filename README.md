# oss-contributor-skill

An Agent Skill that enforces strict pre-flight vetting before coding or opening open-source Pull Requests — catching competing PRs, claimed issues, repo policies, and PR template rules before wasting a single token.

Companion skill to [lifecycle-skill](https://github.com/SohamXYZDev/lifecycle-skill). Built and open-sourced by [Soham Mitra (`SohamXYZ`)](https://www.sohamxyz.com).

## What it does

- **Zero-waste pre-flight checks (`gh` CLI):** Checks `--state all` for competing or rejected PRs, repo permissions, assignees, claim comments, `CONTRIBUTING.md` / AI policies, and enforces max 1 open PR per repository.
- **Surgical diffs:** Reuses existing repo helpers, avoids unrelated refactors, and runs targeted verification tests + `git diff --check`.
- **Convention matching:** Checks recently merged PRs to match title, commit, and body style.
- **Template integrity & approval gate:** Keeps `PULL_REQUEST_TEMPLATE.md` checklists verbatim, writes plain developer-voiced PR descriptions, and pauses for review before calling `gh pr create`.

## Install

### Using `skills` CLI (Claude Code, Cursor, Codex, Antigravity, etc.)
```bash
npx skills add SohamXYZDev/oss-contributor-skill
```

### Claude Code (manual)
```bash
git clone https://github.com/SohamXYZDev/oss-contributor-skill.git ~/.claude/skills/oss-contributor
```

### Antigravity
```bash
git clone https://github.com/SohamXYZDev/oss-contributor-skill.git ~/.gemini/config/skills/oss-contributor
```

## Works great with

- [lifecycle-skill](https://github.com/SohamXYZDev/lifecycle-skill) — continuous high-EV execution workflow with approval gates, CAPTCHA escalation, and anti-ban discipline.

## License

MIT — see [LICENSE](LICENSE).
