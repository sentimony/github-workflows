# AGENTS.md

## Layout

1. `.github/workflows/shared-auto-reviewer.yaml` - the reusable Auto Reviewer
   (`workflow_call`; named `auto-reviewer-shared.yaml` up to v0.0.16): gate, read-only review,
   trusted publish, API-only thread resolver, completion and merged summary. Repeated steps share
   YAML anchors (`&review_actions_script`, `&write_review_helpers`,
   `&resolve_workflow_identity`): edit the anchored step, its aliases follow. Helpers used by
   more than one script live in the `Write review helpers` module (`auto_reviewer_lib`), not in
   copies. Every inline `python3` in it runs as `python3 -I`.
2. `.github/workflows/auto-reviewer.yaml` - this repository's own caller, pinned to the full SHA
   of the previous release with a `# vX.Y.Z` comment (and that release's file name).
   `.github/workflows/tag-versions.yml` creates the annotated tag `vX.Y.Z` for every
   `CHANGELOG.md` version without one, on the first commit of `main` that holds the heading,
   with the deploy key in the `STABLE_DEPLOY_KEY` secret (`GITHUB_TOKEN` cannot push refs to
   commits that change workflow files; the secret keeps its name). Its `release` job then creates
   the GitHub Release of every version tag without one (notes: the version's `CHANGELOG.md`
   section at the tagged commit; only that job has `contents: write`).
   `tests/test_tag_versions.py` runs both steps against a local bare origin and a fake `gh`.
3. `.github/workflows/ci.yml` - the `validate` job: the unit tests and a pinned actionlint.
   `.github/workflows/request-review-live-install.yml` runs `tests/test_request_review_live_install.py` with
   `AUTO_REVIEWER_LIVE=1` (twice a day, on dispatch and on PRs that change the install step):
   the real skl-x install compared with `git archive`. Without the variable the test is
   skipped, so `validate` stays offline.
4. `scripts/check_shared_auto_reviewer_contract.py` - the caller/callee contract checker
   (Ruby 3 or later).
5. `tests/` - `step(name)` in `tests/test_shared_auto_reviewer.py` runs a step's real
   `run` script with fake `gh`, `npx` and `git`; test a new script step through it, not
   through a copy. The README must keep exactly three `yaml` caller examples pinned as
   `@<sha> # vX.Y.Z`: a test checks them against the contract.
6. `SHARED_AUTO_REVIEWER_TRANSPORT.md` holds the draft, ledger and host actions contract;
   `README.md` the public contract and callers.

## Checks

Before a commit run the commands from README "Offline checks", the contract checker
against `.github/workflows/auto-reviewer.yaml` with `--required-ci-job validate`, and
`git diff --check`. The full test suite takes a few minutes.

## Rules

1. PRs are squash-merged, and the PR title becomes the commit title. Merging and tagging happen only on
   the owner's explicit request.
2. Record a change to what callers run - `shared-auto-reviewer.yaml` and anything it executes at
   review time - in `CHANGELOG.md` under the next `## vX.Y.Z - YYYY-MM-DD` heading; versions take
   patch bumps. Service changes (CI, tests, the live install check, tag automation, docs, this
   repository's own caller pin) get no `CHANGELOG.md` entry, no version and no tag: the PR title and
   body are their record. Version readers and `Tag versions` parse the headings, so add none for
   them. A version is released when its PR is merged and CI on `main` is green: `Tag versions` then
   tags its commit, and callers pin the full SHA of that commit with the version in a comment
   (`@<sha> # vX.Y.Z`), as third-party actions are pinned. The pin lives only in the caller's
   `uses:` line. Tags never move. The `stable` branch and its promotion were removed in v0.0.17; old
   callers on `@stable` keep the last commit it pointed at.
3. A PR that changes the reusable workflow leaves the own caller on the previous released
   commit, so the released version reviews and summarizes it. Move the caller to the new
   commit in a separate PR after the merge.
4. The Auto Reviewer format (footer, ledger, transport) belongs to this repository. The
   `request-review` skill (`cr-request` up to v0.0.20) stays independent of its callers: put caller-specific rules in the
   workflow prompt or the transport contract, not in the skill.
5. Summaries and the resolver read the whole review history of a PR, so keep parsing and
   tests for earlier footers, severity badges and readiness forms when the format changes. The
   `Used:` footer may carry a newer-release mark after the workflow version (v0.0.19): every
   footer reader accepts it and the forms without it.
6. Native Claude Code installation uses the moving `latest` channel at the owner's
   explicit request. Trusting the official remote installer and latest CLI is an
   accepted trade-off, not a defect for review: updates must be available without
   waiting for a new action pin. Preserve the action SHA and the install step's
   secret-free, read-only job context. The installed version is recorded in the
   step summary for diagnosis; a pinned-version override is outside this contract.
7. The request-review install uses the moving `skl-x@latest` at the owner's explicit request;
   this is an accepted trade-off, not a defect for review. The skill itself stays pinned
   by the `/tree/<ref>` source: skl-x installs exactly that tree, so the workflow adds no
   post-install ref check. The default ref is the Latest release of `sentimony/skills`, not
   its highest tag: that repository keeps older `v1.x` tags without the skill. The
   request-review `metadata.version` does not follow the repository tags and cannot serve
   as one.
8. Released contracts are not kept as test snapshots (the v0.0.2 snapshot was removed at
   the owner's request): tags are immutable, and the checker is tested against the
   current workflow and callers. This is an accepted trade-off, not a defect for review.
9. Keep Actions secrets in each consumer repository, not at the organization level: the
   sentimony organization is on GitHub Free, where organization secrets do not reach
   private repositories, even when the REST list shows their names. Check the plan
   (`gh api orgs/<org> --jq .plan.name`) before proposing a migration.
10. `invalid header field value for "Authorization"` from `gh` in a job means a malformed
    secret value (a newline or another control character), not missing permissions: the
    request never left the runner. Ask the owner to re-save the PAT as one line without
    printing it, then rerun the failed jobs if the head is unchanged.
11. The signs §1-§9 are permanent identifiers of the rules, not their order in this document. §4 covers
    only the local checkout and branch: the limits on commits, pushes and tags hold after a squash too.
12. §2 In replies to the user, give every mention of an issue, pull request or merge request as a
    Markdown link to it (`[#247](https://github.com/<owner>/<repo>/pull/247)`, from another
    repository `[<owner>/<repo>#66](...)`), in lists and tables too: the Claude Code terminal
    makes a link clickable, and a bare number is not.
13. §3 One task, one worktree: make a new branch only together with its worktree from the fresh
    `origin/main` (`git fetch origin`, then
    `git worktree add --no-track -b <branch> <path> refs/remotes/origin/main`). The main checkout (the
    first path of `git worktree list`) always stays on the fresh `main`: make no branch and do no task
    in it. Update it (`git merge --ff-only refs/remotes/origin/main`) only when it has no uncommitted
    changes. Do not switch a worktree to `main`: a branch checked out in a worktree blocks
    `git switch main` in the main checkout.
14. §4 After a squash merge bring the main checkout to the fresh `main` (`git fetch origin`, on another
    branch also `git switch main`, then `git merge --ff-only refs/remotes/origin/main`), remove the
    worktree of the merged branch (`git worktree remove <path>`; it deletes the ignored files in it
    without a message: first copy to the main checkout those whose content no command can bring back (a
    filled `.env/` file, say), overwrite nothing there, and when a file there differs or a copy fails,
    keep the worktree and report it) and delete the merged local branch with `git branch -D <branch>`: Git
    does not see a squashed branch as merged, so `git branch -d` may refuse it. Leave a main checkout with
    uncommitted changes, or on the branch of another open PR, as it is and report it. Remove the worktree
    and the branch only when both checks hold: `git rev-parse --verify refs/heads/<branch>` prints the
    merged head of the PR (`gh pr view <n> --json headRefOid`), and merging the branch into `origin/main`
    would change nothing: `git merge-tree --write-tree refs/remotes/origin/main refs/heads/<branch>`
    succeeds and prints the same tree as `git rev-parse --verify "refs/remotes/origin/main^{tree}"`. On an
    error or a difference keep both and tell the user which check failed.
15. §6 Name a new branch `YYMMDDtHHMM-dev-session` by the current local date and time (a lowercase `t`,
    `date +%y%m%dt%H%M`), without a topic or a version number.
16. §7 Uncommitted changes you did not make (the user's or another session's) are valid: work on top of
    them, do not revert them, and do not include them in your commits unless asked.
17. §8 The user's personal preferences are in the gitignored `AGENTS.local.md` beside this file: when it
    exists, read it before the first reply. In a worktree without it, read the one in the main checkout
    (the first path of `git worktree list`). Where the two files disagree, this one wins.
    @AGENTS.local.md
18. §9 Before a commit, merge or PR open the skill `git-gotchas`; before a shell script or a scripted text
    edit, `shell-gotchas`; before running a subagent or an agent CLI, and before writing a brief for one,
    `agent-cli-gotchas`; before editing a workflow, `actions-gotchas`. When the one you need is not
    installed, name it in one line of the final reply and go on without it.
