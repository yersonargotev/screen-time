# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues. Run every `gh` command as `moonlink gh <args>`: MoonLink runs the real `gh` as the `yersonargotev` account that owns this repo, whichever gh account is active. Never run plain `gh` here, and never `gh auth switch`.

## Conventions

- **Create an issue**: `moonlink gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `moonlink gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `moonlink gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Make an issue a sub-issue of a parent**: `moonlink gh issue create --parent <parent> ...`, or `moonlink gh issue edit <parent> --add-sub-issue <child>` afterwards (`gh` 2.94+). Older `gh`: `moonlink gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>` (database id, as in **Blocking** below). Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `moonlink gh issue create --blocked-by <n>,<n> ...` or `moonlink gh issue edit <child> --add-blocked-by <blocker>` (`gh` 2.94+). Older `gh`: `moonlink gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`moonlink gh api repos/<owner>/<repo>/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `moonlink gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by` (open blockers only; 0 means startable). `moonlink gh issue view <n> --json blockedBy` also lists closed blockers, so filter it: `--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`.
- **Comment on an issue**: `moonlink gh issue comment <number> --body "..."`
- **Apply / remove labels**: `moonlink gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: post the explanation with `moonlink gh issue comment <number> --body "..."`, then `moonlink gh issue close <number>`. On an already-closed issue, `moonlink gh issue close --comment` drops the comment and still exits 0.

Infer the repo from `git remote -v`; `moonlink gh` picks the account and repo from the `origin` remote (`yersonargotev/screen-time`).

File issues only into the user's own repo. Never file into `mattpocock/skills` (the repo these skills come from) unless the user owns it. In a fork, `gh` can default to the upstream parent, so before the first `moonlink gh issue create` of a session, check the target with `moonlink gh repo view --json nameWithOwner` and confirm it with the user if it is not their repo.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `moonlink gh pr view <number>`, then `moonlink gh pr view <number> --comments` (off a TTY, `--comments` prints only the comments, not the body), and `moonlink gh pr diff <number>` for the diff.
- **List external PRs for triage**: `moonlink gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Comment / label / close**: `moonlink gh pr comment`, `moonlink gh pr edit --add-label`/`--remove-label`, `moonlink gh pr close`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `moonlink gh pr view 42` and fall back to `moonlink gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `moonlink gh issue create --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: list the map's open sub-issues with no assignee and no open blocker, in map order; the first wins. `moonlink gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`. Without sub-issues, read the children from the map's task list instead, and drop any with an assignee or an open issue in its `Blocked by` line.
- **Claim**: `moonlink gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: `moonlink gh issue comment <n> --body "<answer>"`, then `moonlink gh issue close <n>`, then add a context pointer (gist + link) under the map's `## Decisions so far` heading.
