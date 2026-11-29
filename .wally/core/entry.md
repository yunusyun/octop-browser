# SOP task routing

First read `.wally/core/scope.md` to classify the current request. Handle consultation, read-only analysis, unrelated conversation and lightweight documentation directly; an existing or missing branch task does not activate SOP. Use the routing below only for development requests or explicit requests to start/resume SOP.

From the repository root, use `python3 .wally/scripts/sop_context.py` to match the actual branch against `.wally/plans/*/00-overview.md`. Reuse known branch and task status instead of listing directories or rechecking the branch and overviews.

- Unversioned historical task: read `.wally/compat/v1/CODEBUDDY.md`, or the snapshotted AGENTS.md/CLAUDE.md. Resolve old review/commit/docs/template/Clarify references against this snapshot while executing tools in the actual repository. Never mix current rules into an old contract. A missing snapshot blocks recovery; do not migrate implicitly.
- Versioned task: read workflow.md under the task's bound SOP Rules path, then `.wally/profiles/project.md`, `.wally/rules/` (legacy tasks with their own `profile.md` / `_rules/` remain readable), and the current phase; confirm the current state and next step when resuming context. Load gates.md, interaction.md, and relevant project extensions from the same version. Missing bound files are errors, not permission to fall back to the latest version.
- No bound task (development request): do not pause to ask whether to cut a branch. Follow project Git branch conventions (default `feat/<short-slug>` or `fix/<short-slug>`): if currently on `main`/`master`/`HEAD` (or the user requested a new branch), preserve uncommitted work and automatically run `git checkout -b <new-branch>`; if already on an eligible non-default branch, reuse it directly. Never bind `main`/`master`/`HEAD` as a task branch. Once on the task branch, read `.wally/profiles/project.md`, run `python3 .wally/scripts/create_task.py YYYY-MM-DD_title --branch <task-branch>`, and proceed directly into `01 Clarify` in the same turn while briefly reporting the branch used. If `.wally/plans/design.md` already exists, task creation automatically skips `01 Clarify` (recording the handoff) and enters `02 Plan` directly; delete `.wally/plans/design.md` before `git commit` in `06 Review + Commit`. The script does not switch branches, run tests, or commit.

## Six-phase cycle, knowledge writeback, and stage tailoring

1. 01 Clarify: confirm goals, scope, constraints, and open questions; record the rationale when skipped via `.wally/plans/design.md`.
2. 02 Plan: document impact, call chains, UT/IT strategy, risks, and rollback.
3. 03 Implement + UT + Docs: follow `.wally/rules/`, run unit tests, and perform knowledge writeback to update `.wally/docs/` pages.
4. 04 Deploy: execute deployment and verification per `execution.json`; skip only when both command and guide are empty and record the rationale.
5. 05 IT: run integration verification and record evidence; skip only when both command and guide are empty, and never treat a skip as a pass.
6. 06 Review + Commit: review against `.wally/review.md` and `.wally/commit.md`, verify knowledge updates, update current state and next step, then commit when authorized.

Existing repository instructions and user authorization remain in force. Replaced legacy SOP sections remain available to historical tasks through compat/v1. Resolve substantive conflicts with custom project workflows explicitly.
