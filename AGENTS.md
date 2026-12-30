# angular-env-builder

## Agent skills

### Issue tracker

Issues are tracked in this repo's GitHub Issues (igorissen/angular-env-builder), via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: `GLOSSARY.md` at the root, ADRs in `docs/adr/`. See `docs/agents/domain.md`.

## Git workflow

- Use [conventional commit](https://www.conventionalcommits.org/) standards for all commit messages (e.g. `feat:`, `fix:`, `chore:`, `docs:`).
- Use a git worktree for each feature branch, instead of switching branches in the main checkout.
- Delete the worktree after its PR is merged.
- Never merge a PR automatically — ask the user first.
