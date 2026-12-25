---
name: github
description: "Interact with GitHub using the `gh` CLI. Use `gh issue`, `gh pr`, `gh run`, and `gh api` for issues, PRs, CI runs, and advanced queries."
description_zh: "管理 GitHub Issues、PR 和 CI"
description_en: "Manage GitHub issues, PRs, and CI runs"
version: 1.0.0
display_name: "github"
display_name_en: "github"
visibility: "public"
---

# GitHub Skill

Use the `gh` CLI to interact with GitHub. Always specify `--repo owner/repo` when not in a git directory, or use URLs directly.

## Pull Requests

Check CI status on a PR:
```bash
gh pr checks 55 --repo owner/repo
```

List open PRs:
```bash
gh pr list --repo owner/repo --state open
```

Create a PR:
```bash
gh pr create --repo owner/repo --title "Fix ..." --body "Why + What + How verified"
```

## Issues

List open issues:
```bash
gh issue list --repo owner/repo --state open --limit 20
```

Create an issue:
```bash
gh issue create --repo owner/repo --title "..." --body "..."
```

## CI / Workflow Runs

List recent workflow runs:
```bash
gh run list --repo owner/repo --limit 10
```

View a run and see which steps failed:
```bash
gh run view <run-id> --repo owner/repo
```

View logs for failed steps only:
```bash
gh run view <run-id> --repo owner/repo --log-failed
```

## API for Advanced Queries

The `gh api` command is useful for accessing data not available through other subcommands.

Get PR with specific fields:
```bash
gh api repos/owner/repo/pulls/55 --jq '.title, .state, .user.login'
```

## JSON Output

Most commands support `--json` for structured output. You can use `--jq` to filter:

```bash
gh issue list --repo owner/repo --json number,title --jq '.[] | "\(.number): \(.title)"'
```

## Notes

- Before any write action (create/edit/close/merge), confirm the target repo, branch, and exact change with the user.
- When `gh` is unavailable but a GitHub connector is configured, use the connector's equivalent tools instead.
