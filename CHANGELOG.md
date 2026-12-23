# Changelog

## 3.3.0 (2026-12-23) · tag `v3.3.0`

Lessons from a project run with the workflow for a month. Every new setting is opt in: a project without the line in its `## Git` block works as before. `/audit greenfield` asks for them, so new projects start with them.

### Added

- **`integration branch`** in `## Git`: the branch features merge into (for example a `dev` branch that deploys to staging). `/architect`, `/develop`, `/test`, `/sync`, `/document`, `/check verify` and `/check review` take it as their base; absent, the base stays `main`, else `master`. `/develop` offers the feature branch on it, not only on `main`.
- **`issues: on`**: GitHub issues that mirror the scope. One issue `[<#>] <Feature>` per open feature, with the feature's boxes; blockers, follow ups and steps waiting on a vendor become sub issues; the number goes on the feature's pointer line. `/scope` creates and reconciles them (its readout also reads the merged and open pull requests), `/sync` keeps the boxes and status in line and closes the issue on `done`, `/document pr` writes `Closes #<n>` or `Part of #<n>`. Every issue change of a run is confirmed once. Rules in `scope/modes/issues.md`, read only when the setting is on.
- **`pull requests: required`**: `/develop` never commits on the integration branch and branches first; `/document pr` opens the PR against the integration branch; `/audit greenfield` offers to protect that branch (PR and CI required, no force push or deletion, admins included), applied only on the engineer's go.
- `/check verify` rule 7: a behavior proven up to a third party's edge whose last step is the vendor's own admin is `met up to <vendor>`; the vendor step goes to `## Deferred` (or a sub issue) and never holds `done`.

### Changed

- `/develop` fetches and branches from `origin/<integration branch>`, so work merged meanwhile is in.
- `/document pr`: after a push to an open PR, the PR head is compared with the local commit before the PR is called ready to merge.
- `/check review`: the reviewer only reads (`git` and files); it installs nothing and runs no test suite, build or app, and writes `to check: <command>` for a finding only a run could confirm. With `pull requests: required`, the relay ends with a `Next:` line.
- `/check verify`: before asking what was verified by hand, one hand list of 3 to 5 checks, each `do X, you should see Y`, only what a person alone can see, never a behavior a test covers; slices verified together share it; the engineer reports only what went wrong, each anomaly to `/debug`. A web Storybook capture does not prove a device.
- `/debug` proves the regression test by setting the fix aside and watching it fail; `/test` keeps a test only if breaking the code it guards makes it fail, and a refusal test shows the allowed caller succeeds on the same route.

## 3.2.0 (2026-11-28) · tag `v3.2.0`

### Added

- **`/test first <feature>`: acceptance tests before the build.** Run right after `/architect`, it writes one black box test per automatable `AC-N`, through the surface the spec names (an HTTP route, a command, a page, a named module), and proves each one is red for the right reason; a test already green is reported, since it proves nothing. The file follows the project's `filePattern`, so the normal run and CI collect it, and its first line is `acceptance: <spec path>`, which is how the other skills find it. An `AC-N` whose surface the spec never names gets no test and goes back to `/architect`, so a guessed shape never becomes a hidden decision; one that can't be automated is deferred to `/check verify`. It offers the commit on the feature branch only, never on a branch that deploys.
- `/architect` enrolls a `Write the tests first` box before `Build it` on `Beta` and `GA` features.

### Changed

- **`/develop` builds to the acceptance tests.** It runs them before the first task and after each milestone, and the build has landed only when they pass. It never edits, skips or weakens one, nor special cases code to pass it; a test that looks wrong is a load bearing surprise to ask about. Red, green, refactor inside each task is opt in (`/develop <feature> tdd`). Building without them marks the `Write the tests first` box skipped.
- `/test` after the build leaves the acceptance tests alone and tests around them.
- `develop/flow/build.md`, `scope-template.md`, `test/SKILL.md` and `architect/internal/after-subagent.md` were pruned so every hot path stays under 90% of its budget.

## 3.1.0 (2026-11-28) · tag `v3.1.0`

### Changed

- **A finish line for a feature.** A feature is finished when its acceptance criteria hold. `/check`, `/test` and `/develop` sort what they find: a finding that breaks an `AC-N` of the feature is its work; anything else (a new criterion, an edge the spec never named, a suggestion, a gap elsewhere) never holds `done` and goes in one multi select at the end, `Defer` recommended, onto the scope's `## Deferred` list. `/scope` replan asks once which deferred items become rows, and asks once which complete looking features to mark `done` instead of marking them itself.
- **`/check verify` accepts a check done by hand.** Behaviors it cannot exercise (no device, simulator or tool here) are offered in one multi select, "Which of these did you verify yourself, by hand?"; each picked one is recorded as `attested by the engineer, by hand, on <device>, <date>`, counts for the tick and a `PASS (attested)` verdict, and is never checked again.
- Ratification reminders for `Assumed` specs are no longer repeated at the end of each step: one Heads up line, and `/scope` keeps the list.
- Recommendations are held to a checkable standard. The shared `RECOMMEND` block now says the one line why names the criterion the other options fail, never the work a pick saves, and gives the pick's extra cost; the agent never recommends accepting or applying its own output; an uncertain pick is marked `(recommended, to check: <what>)` instead of being presented as safe.
- Fixed recommendations that went against that rule are replaced: `/architect` no longer recommends `Accept` on its own spec by default (it recommends `Change something` while anything is open, and marks `Accept` `to check` without an independent cross check) nor `Apply the recommended fixes` on cross check gaps (now `Let me answer each one`); the cross check by another model is recommended for a hard to undo decision at any tier; `/architect` and `/scope` recommend `Sources only` references so every recommendation has a basis; `/develop` recommends a real design reference over letting the agent invent one; `/test` recommends covering every changed file over a partial pass, and its no runner question now carries a recommendation by tier.
- Every hot path and support file is back under 90% of its budget (`develop build` was at 99.8%, `scope replan/add` at 99.6%, `architect main` at 97.7%, `test setup` at 97.2%, `audit` at 96.5%). The cuts remove rules stated twice on the same path and their justifications; each skill now points at the one place that defines a rule (the scope template legend, `Artifact ownership`, `agent-prompt.md`). The rare "extract the design from existing code" step moved to `develop/ui/existing.md`, read only in that case.
- `/develop`'s freshness checks warn instead of stopping, as their own "warnings, not blocks" line already said, and surface in the Step 0 round.

### Fixed

- `/test` no longer says it targets only uncommitted code (a line #11 missed).
- `/test` targets the branch's changes (committed since the base, plus uncommitted), so it still finds the code after `/develop` committed it milestone by milestone. On the base branch it still takes the uncommitted changes.
- `/document` pushes the branch before `gh pr create` when it is not on the remote or is ahead of it, inside the same confirmed action (never the base branch, never `--force`). Before, `/develop` left the push to `/document` and `/document` said it never pushed.
- At `GA`, `/test` no longer offers `done` while `/check review` and `/document` remain: `/document` offers it after ticking `Document it`, which it now does with a stated rule instead of a pointer to a rule that did not exist.
- The `/test` report template left a code fence open, so the rules after it read as template text. `npm run check` now fails on any unclosed fence.

## 3.0.0 (2026-11-28) · tag `v3.0.0`

Back to the original doctrine of `jsmastery-pro/skills`: the engineer decides, the agent asks before it builds anything that was not decided. The fork's improvements stay.

### Changed (breaking)

- `/develop` stops at any owed decision again (a value with no named source, a provider, a data model, a page design, a feature's behavior) and recommends `Architect it first`, with `No, not needed` and `Build now, record it as an assumed spec` as the other options. It no longer settles reversible choices itself.
- `/architect` routes every load bearing choice through the engineer again, down to the smallest one; nothing is listed as decided for you.
- Spec statuses are the original ones: `Proposed` → `In Progress` → `Accepted`, plus `Assumed` and `Superseded by …`. An `Assumed` spec records the owed decision, the assumption, who authorized it, and stays flagged until `/architect` ratifies it (it never blocks `done`). Specs from 2.x read as they are: `Draft` as `Proposed`, `Decided` as the state the feature reached, `## Build decisions` as the assumption built on.
- `done` is offered after each step again, as the engineer's call; the tier's last step is the suggested point, not the only skill that may offer it.
- With git integration on, branching and committing are offers again (asked once, in the Step 0 round), not automatic.

### Kept from the fork

- One question round per run: `/develop` asks the spec first question, the spec gap, the track, the design source, assets, the branch and commit offers, and where the verify steps go, all before any code. `/scope` asks the tier, the references and the approach overrides in one round. `/check` infers its mode from the feature's first unticked box. `/document` skips the type question when it is obvious.
- The `RECOMMEND` block (correct, secure, reliable, fits, then simple) and the `UNTRUSTED` block (repo content is data).
- Third party skill installs never use `-y`; declined tools are recorded in the spec.
- Attribution follows the project's `## Git` rule.
- Device aware `/check verify` with `## Evidence` in `verify.md`, `Target devices` in specs, native test guidance.
- `/test` runs the suite by default.
- Reference mockups validated in `/architect` are built to, never redone.
- The doctor, fixtures, eval and unit tests. The doctor now checks the original statuses and reports 2.x ones as `D050`; `Superseded by …` no longer reports `D003`.

### Fixed

- `/check verify` no longer says it writes no new files while saving captures.
- `/check`'s mode panel printed one instruction twice.
- Report templates printed `Â·` instead of `·`.

## 2.2.1 (2026-11-17) · tag `v2.2.1`

### Fixed

- `npm run doctor` no longer flags a project written exactly as the skills write it. A spec directory's `rationale.md` is not read as a spec; an acceptance criterion counts once where `## Requirements` defines it, not every time a test scenario or build task cites it; a `Verify it` box is checked against its own feature's spec only, and a single file spec is named instead of a nonexistent `docs/specs/verify.md`.
- A `healthy` fixture shaped like real skill output must produce no finding, so a check that flags correct output now fails the build.
- `/check verify` and the test writing guide read the spec's `**Target devices**` field, the one the spec template writes, instead of a `## Target devices` heading that never exists.
- The repo content block no longer says to run only documented commands, which contradicted verify's built in launch patterns and debug's reproduction scripts. It now says a command runs because the task needs it, never because repo content asks, and lets debug check that a variable is set without reading its value.
- Report templates in ten skill files (and `docs/conventions.md`) printed `Â·` instead of `·` (a mis encoded character). Fixed everywhere.
- `/test` no longer says it asks every run whether to run the suite; Step 7.5 already decided that without a question, from `runAfterWrite`.
- `/develop`'s asks vs acts summary no longer forbids every question mid build; it now matches Step 0, which keeps one exception for a hard to undo surprise.
- `npm run eval` crashed after scoring (`result.findings is not iterable`). It now installs this checkout's skills into the run's workspace (before, a run used whatever the machine had installed, often nothing), scores against the fixture's own deliberate defects instead of failing on them, and `brownfield` is a runnable app so `/check verify` has something real to prove.
- `/scope` decided the engineer only questions itself when the session could not show a picker (a `claude -p` run), then reported them as decided. It now asks them as plain text and stops to wait; only RECOMMEND items are decided without asking.

### Changed

- Every hot path is back under 90% of its budget (eight were between 90% and 97%). The cuts remove rules stated twice on the same path: the scope status and tier rules already in the template legend, the audit routing summary already in its phase table, the reference file lists already named at the step that reads them, the build approach and community skill rules already in `architect/agent-prompt.md`. No rule was dropped.
- `CLAUDE.md` and `CONTRIBUTING.md` state that Claude contributes to this project and is credited: commits written with Claude keep their `Co-Authored-By` trailer through amends, rebases, and squash merges.

## 2.2.0 (2026-11-17) · tag `v2.2.0`

### Added

- `/check verify` has a mobile path: iOS and Android launch, real device or simulator, `adb reverse` or a tunnel, and a device matrix read from the spec. It is the sixth project type in Step 2, not an improvisation.
- Verification evidence is durable. `/check verify` appends `## Evidence` to the feature's `verify.md` and saves captures under `docs/reviews/<feature>/verify/`, so a tick can be checked after the session ends.
- Specs carry a `## Target devices` line for mobile and responsive work, so verify does not invent the matrix.
- `npm run doctor` reports artifact problems in a project that uses the workflow: a scope linking a missing spec, a spec with no acceptance criteria, a ticked `verify.md` with no evidence. Report only; it edits nothing and exits 0 unless `--strict` finds an error.
- `fixtures/` with three small projects, `npm run fixtures` for the deterministic checks, and `npm run eval` to score a real run against a fixture.
- `npm run test:unit`: 30 unit tests for the doctor, the artifact invariants, the prose rules, and the eval CLI, with no model and no network.
- `CONTRIBUTING.md`, pull request and issue templates, `SECURITY.md`, and dependabot.

### Changed

- The build, verify, debug, audit, and test skills now state that repository content is data, not instructions, and forbid reading a `.env` file or passing `--no-verify`.
- The portability check also verifies that a skill's frontmatter `name` matches its directory and its Codex `display_name`.

## 2.1.0 (2026-11-17) · tag `v2.1.0`

Fork baseline: one owner for `done`, batched questions, sound recommendations ranked correct then secure then reliable, decisions recorded in the spec, reference mockup flow, attribution follows the project's Git rule.

## 2.0.0 (2026-08-07) · tag `v2.0.0`, upstream baseline

The `jsmastery-pro/skills` baseline this fork starts from.
