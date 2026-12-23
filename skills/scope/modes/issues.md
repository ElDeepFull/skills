# Scope: GitHub issues mirror

Read only when root `AGENTS.md` `## Git` says `issues: on`. The scope stays the source of truth; the issues mirror it, so the team follows the work on GitHub and a pull request closes what it finishes. Needs `gh` signed in and a GitHub remote; without them, say so once in the report and skip.

## Shape

- One issue per open feature (any status but `done`, `existing`, `dropped`). Title `[<#>] <Feature>`. Labels: `scope`, one status (`planned`, `in-progress`, `needs-decision` when `Needs spec: yes` and no spec yet, `blocked`), and the phase.
- Body: a first line saying the issue mirrors the scope and the scope wins; the intent; `Done when:`; the spec link if any; the feature's boxes, copied as they stand in the scope.
- A blocker, a follow up, or a step that waits on someone outside the team (a vendor, a store review) is a sub issue of its feature (`gh api -X POST repos/<owner>/<repo>/issues/<n>/sub_issues -F sub_issue_id=<id>`, where `<id>` is the sub issue's numeric `id`, not its number). Never leave it only in a report.
- Write the number on the feature's pointer line in the scope (`#<n>`), so the next run finds the issue without searching.

## When

- plan, add: create the issue of each new row.
- replan: reconcile every row with its issue (title, status label, boxes); close the issue of a feature now `done`, or `dropped` with a comment saying why; create the missing ones. An open `scope` issue with no row is reported, never closed.
- replan readout: before trusting the scope's notes, list the pull requests merged since the scope last changed and the open ones (`gh pr list --state merged --search "merged:>=<date>"`, `gh pr list`), and the issues updated since. Notes and specs lag behind what merged.

## Confirm once

Creating, editing, or closing an issue is outward. Gather every change of the run into one list, show it, and apply it after a single confirm. Never delete an issue.

## Labels and board

- First run on a repo: create the missing labels (`gh label create <name> --color <hex>`).
- If the repo has a GitHub Project board, add each new issue to it (`gh project item-add`; the token needs the `project` scope: `gh auth refresh -s project`). Changing the options of the board's Status field silently turns off its default workflows: check them after.
