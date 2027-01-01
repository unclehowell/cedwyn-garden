# Agent notes — cedwyn-garden

Status: retained copy of the old `garden` branch (retired Garden City Cymru shop app). Not built, not deployed, not the source of https://bucklerfamily.estate/garden/. See `README.md`.

## Release rules (Garden SOP)

- Make every change through a pull request. Do not push to `main`.
- If a PR is already open for this work, update that PR. Do not open a parallel PR and do not run a parallel preview deploy.
- Show the preview to the owner before any deploy or merge. Merge only after the owner accepts the preview.
- Keep `CHANGELOG.md`, `README.md` / `APP-README.md` and this `agent.md` in the same PR as the change.
- Use semantic versions. A docs/status release increments the patch number by 0.0.1 only. The current staged release is 1.0.1. Do not add a new bump unless the scope changes.
- Auto-merge only after 4 hours with no activity. New activity resets the 4-hour timer.
- State the rollback in the PR before merge.

## Preview limit for this PR (cedwyn-garden#7)

An ad-hoc Cloudflare preview of /garden/ was made from the estate `site` branch and rendered HTTP 200 (title "The Flower Garden · Cedwyn"). That preview shows the current built estate site, not the contents of this PR. This repository is not read by the estate build, so this PR cannot change /garden/ and has no rendered preview of its own. The files changed here are docs only (`README.md`, `APP-README.md`, `section.json`, `CHANGELOG.md`, `agent.md`).

The GitHub Pages mirror https://unclehowell.github.io/cedwyn-garden/ returns 404. This is recorded and unchanged.

## Rollback

No production deploy comes from this repository. To undo this release, revert the merge commit of PR #7 on `main` (or open a revert PR). Section version returns to 1.0.0 and the status text returns to the previous copy. No site build or Cloudflare action is needed.

## Approval gate

Draft until the owner accepts the preview and approves the merge. No merge, deploy, publish or Cloudflare project change without owner approval.

— Freebuff (garden audit)
