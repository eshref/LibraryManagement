# GitHub Issues

Use `gh` to work with issues in `eshref/LibraryManagement`. Add `--repo eshref/LibraryManagement` to `gh issue` and `gh pr` commands.

## Tickets

- To publish a ticket, run `gh issue create --title "<title>" --body-file <file>`.
- To fetch a ticket, run `gh issue view <number> --json number,title,body,state,labels,comments`.
- To find tickets, run `gh issue list --state open` and filter with `--label` as needed.
- Use `gh issue edit <number> --add-label "<label>"` or `--remove-label "<label>"` to update triage labels.
- To record a resolution, post it with `gh issue comment <number> --body-file <file>` and close the issue with `gh issue close <number>`.

## Parent issues and blockers

- Link a child to a parent with `gh api --method POST repos/eshref/LibraryManagement/issues/<parent>/sub_issues -F sub_issue_id=<child-id>`.
- Make an issue depend on a blocker with `gh api --method POST repos/eshref/LibraryManagement/issues/<issue>/dependencies/blocked_by -F issue_id=<blocker-id>`.
- Get the issue database ID with `gh api repos/eshref/LibraryManagement/issues/<number> --jq .id`.
- If native relationships are unavailable, put `Part of #<parent>` and `Blocked by: #<blocker>` near the top of the child issue as applicable. Add the child to its parent's task list. A ticket is unblocked when every blocker is closed.

## Pull request triage

**PRs as a request surface: no.**

If enabled, list external PRs through `gh api --paginate 'repos/eshref/LibraryManagement/pulls?state=open'`. External PR authors have an association other than `OWNER`, `MEMBER`, or `COLLABORATOR`. Use `gh pr view`, `gh pr view --comments`, and `gh pr diff` to read a PR. Use `gh pr comment`, `gh pr edit`, and `gh pr close` for triage actions.

## Wayfinding

- Create a map issue with the `wayfinder:map` label and sections for Notes, Decisions-so-far, and Fog.
- Link tickets as sub-issues and apply the appropriate `wayfinder:<type>` label (`research`, `prototype`, `grilling`, or `task`).
- Use `gh api --paginate repos/eshref/LibraryManagement/issues/<map>/sub_issues` to find the first open, unassigned, unblocked child in map order. If using the task-list fallback, follow that order and check each ticket's blockers.
- Claim a ticket with `gh issue edit <number> --add-assignee @me`. To resolve it, comment with the answer, close the ticket, and add a summary and link to the map's Decisions-so-far.
