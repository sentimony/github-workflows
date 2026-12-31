# Changelog

One version covers every workflow in this repository. Each version lists its changes
per workflow, newest first. Callers pin the full SHA of the commit of a version, which its
tag `vX.Y.Z` points to.

## v0.0.22 - 2026-12-31

### shared-auto-reviewer

1. The prompt says when a changed file counts as read: every hunk of it in `diff.patch` was read. A
   file whose other lines were not opened is no coverage gap (before: "a file in diff.patch was not
   read" could mean the whole file, and reviews with four `PASS` and no findings ended as
   `Not ready`; sentimony/github-workflows#40).
2. The workflow checks the coverage the reviewer reports. The target has the list of changed files
   (`files.json`), the agent writes `coverage.json` with the paths read and not read, and a new step
   compares the two. A changed file that is not listed as read means `Not ready`: pre-validation
   sends the draft back once when the lists are missing, malformed or incomplete, or when the
   readiness disagrees, and publish renders `Not ready` with a `Coverage check` line that names the
   files (up to 8000 bytes of names, then the count of the rest). The lists are the reviewer's own
   account: a file wrongly listed as read is not detected. Splitting large diffs and checking dispatch
   follow in a later version.
3. After an accepted defer or a verified fix, the completion step reads the readiness and the verdict
   table above Details only: a quoted `Ready` line in the evidence cannot lift a `Not ready` review.
4. The errors of a rejected draft are printed with workflow commands stopped, because they quote paths
   of the pull request.
5. Publish takes the review artifact only when the review job of the same attempt succeeded, so a re-run
   cannot post the review of an earlier attempt.

## v0.0.21 - 2026-12-12

### shared-auto-reviewer

1. The review runs the `request-review` skill of `sentimony/skills` instead of `cr-request` of
   `sentimony/agentic-workflow` (sentimony/github-workflows#40). The install step takes the Latest
   release of `sentimony/skills` (its highest tag is an old `v1.x` without the skill), and
   `REVIEW_SKILLS_REF` now pins a full commit SHA of `sentimony/skills`: a caller with a value
   that points into `agentic-workflow` must clear or replace it. The signature and the `Used:`
   footer name `request-review` and link its skills.sh page; history readers keep accepting the
   `cr-request` signatures and footers.
2. The verdict table has the four verdicts of request-review:
   `| Requirements | Scope | Code | Risk | Critical | Important | Minor |` (before: `Intent`,
   `System`, `Craft`). The pre-validation, the publish check, the fallback Next step and the
   completion step read the new table; the gate and the completion step still read the three-axis
   table of earlier reviews.
3. An `UNASSESSED` verdict means `Not ready`. Pre-validation sends a draft with an `UNASSESSED`
   verdict and any other readiness back to the agent once, and publish renders `Not ready` (red
   mark, `failure` status) whatever the draft says (before: `Ready` with an unassessed axis
   posted a green status).
4. The prompt requires a fresh reviewer subagent dispatched with the Agent tool instead of a
   self-review, asks for the skill's `independence` value under Coverage, and asks for `Not ready`
   when a changed file was not read or the review was not independent. Only the `UNASSESSED` rule
   is checked by the workflow so far; splitting large diffs and checking dispatch and coverage
   follow in a later version.

## v0.0.20 - 2026-12-02

### shared-auto-reviewer

1. The Critical, Important and Minor columns of the Summary table count the open findings on the
   head: the findings of the pass plus the findings of the previous review that are still
   `NOT_ADDRESSED`, except those with `defer_decision: ACCEPTED` (before: the pass only, so a
   carried-over open finding left the table at 0/0/0 next to a readiness that was not `Ready`).
   One number per column, no split into new and carried. The prompt rule and the publish check
   (`summary counts differ from draft`) change together; the commit status description
   (`Critical N, Important N, Minor N; <readiness>`) reads the same table, so it carries the
   same numbers, and the all-zero fallback to `Ready` now means no open finding. Reviews posted
   before keep their counts; history readers are unchanged.

## v0.0.19 - 2026-12-01

### shared-auto-reviewer

1. A fresh PR no longer shows cancelled Auto Reviewer jobs. The workflow-level concurrency group
   is per head, and the `workflow_run` run that follows the finished CI cancelled the
   `pull_request` `opened` run of the same head while its gate or review was still going (jobs
   `cancelled`, the PR merge box counted them as failing). Now the `workflow_run` run does not
   cancel: it waits for the run of that head and then ends as skipped when the head is reviewed
   already (`cancel-in-progress: ${{ github.event_name != 'workflow_run' }}`); every other event
   keeps cancelling. The gate of an `opened` run whose CI has not finished ends at once as a
   success with the note `waiting for CI`, and the jobs after it end as skipped.
2. The prose of a review follows the language of the PR description (before: always English): the
   majority of the prose when the description mixes languages, then the language of the PR title
   when the description is empty or has no prose, then English. The prompt carries the rule; the
   description only selects the language. The frame stays English and parseable: the
   `Readiness:` line and its three states, the table headers, the verdicts, the severity names,
   the finding IDs, the section names, the `Used:` footer and the merged summary. The deferral
   reply and the deferred issue of the completion step are fixed English strings.
3. The `Used:` footer of a review and the last line of the merged summary name a newer release:
   `<sup>[v0.0.17](<commit link>) → [v0.0.18](<release link>)</sup>` after the workflow version
   while the pinned version is older than the Latest release of `sentimony/github-workflows`.
   A trusted step reads the release with the job token; a failed lookup, a caller without a named
   version, or an equal or newer pin leaves the footer unchanged. History readers keep the `v0.0.17`
   and `v0.0.18` footers and read the footer with and without the mark.

## v0.0.18 - 2026-12-01

### shared-auto-reviewer

1. The readiness line of a review has a plain label, the state in bold and a colored mark after
   it: `Readiness: **Ready** $\color{green}✓$`, `Readiness: **Ready with fixes** $\color{orange}✓$`,
   `Readiness: **Not ready** $\color{red}✗$` (before: `**Readiness: Ready**`). The completion step
   rewrites the line to `Ready` with the green mark, and keeps rewriting every earlier public
   form in its own form. The draft contract (`**Readiness:** <state>` and nothing else on the
   line) and the commit status description (`Critical 0, Important 0, Minor 0; Ready`) are
   unchanged.
2. The `Used:` footer of a review reads
   ``Used: <sub>model</sub> `claude-sonnet-5-5 medium` · <sub>skill</sub> `cr-request` <sup>[0.0.23](https://www.skills.sh/sentimony/agentic-workflow/cr-request)</sup> · <sub>workflow</sub> `shared-auto-reviewer` <sup>[v0.0.18](https://github.com/sentimony/github-workflows/commit/<sha>)</sup> · `143,575 tokens` · `$0.1645```:
   the labels `model`, `skill` and `workflow` in `<sub>`, the linked versions in `<sup>`, tokens
   and cost as whole code spans. History readers keep the `v0.0.17` footer and every earlier one.
3. The merged summary comment holds the `**Review usage**` table and the `Used:` line only. The
   `**Review cycle summary**` block with the counts table (Critical, Important, Minor, Fixed,
   Rejected, Deferred, Undetermined) left the comment: the step that gathers the summary prints
   it to the job log and the step summary of its run. Nothing read the counts from the comment.
4. `Run time` in the merged summary, the `Total` row included, reads `2 min 11 sec` in a code
   span (before: seconds only, `131 sec`): the minutes are always shown and there are no leading
   zeros (`0 min 59 sec`, `0 min 0 sec`).
5. The last line of the merged summary follows the review footer:
   ``Used: <sub>workflow</sub> `shared-auto-reviewer` <sup>[v0.0.18](https://github.com/sentimony/github-workflows/commit/<sha>)</sup>``.

## v0.0.17 - 2026-11-16

### shared-auto-reviewer

1. Renamed from `auto-reviewer-shared`: the file is `.github/workflows/shared-auto-reviewer.yaml`
   (the workflow is named `Shared Auto Reviewer`), and the transport document, the contract
   checker and the tests follow (`SHARED_AUTO_REVIEWER_TRANSPORT.md`). There is no copy under
   the old name: a caller keeps `auto-reviewer-shared.yaml` while it pins a commit up to
   `v0.0.16`, and changes the name together with the pin. Entries below `v0.0.17` keep the old
   name as written. The reviewer's internal draft signature names the file
   `shared-auto-reviewer.yaml`; history readers still accept the earlier names.
2. No Markdown headings in a public comment, review or summary: a section name is a bold line
   (`**Readiness: Ready**`, `**Review cycle summary**`, `**Review usage**`, and the section
   names in Details). Headings that the draft holds in Details, ATX or setext, outside code,
   are rewritten as bold lines, and the prompt asks for bold names. The completion step and
   history readers accept every earlier public readiness form (`Readiness: **Ready**`,
   `## Readiness: Ready`) and the new one.
3. The `Used:` footer of a review has no durations and reads
   ``Used: model `claude-sonnet-5-5 medium` · skill `cr-request` 0.0.23 · workflow `shared-auto-reviewer` v0.0.17 · 143,575 tokens · $0.1645``:
   labels `model`, `skill` and `workflow`, names in code spans, plain linked versions (no
   superscript, no `#`), plain tokens and cost; without usage data the model, tokens and cost are
   omitted. A tag ref now shows as written (`v0.0.4`, before `0.0.4`). History readers keep
   every footer of `v0.0.13`-`v0.0.16`. The ledger's `duration_seconds` stays the agent step and
   is `null` for a review with the new footer.
4. The merged summary has one `Run time` column in place of `CI time` and `Model time`: the
   duration of the Actions run that published each review, read through the API from the
   ledger's `run_id` (start to last update, as the Actions UI shows it). The run that builds the
   summary is still in progress, so its round counts from the run's start to now; the summary
   built when the PR merges has every run complete. A review without a valid ledger, or a run
   the API no longer returns, shows `unknown`. `Total` stays bold and its values are code spans.
   The last line is ``Used: workflow `shared-auto-reviewer` v0.0.17``, resolved like the review
   footer. Both summary jobs request `actions: read`, which callers already grant. The workflow
   identity step is shared by the review and both summary jobs.

### tag-versions

1. New workflow: after a green CI run on `main` (or on dispatch) it creates the annotated tag
   `vX.Y.Z` for every `## vX.Y.Z` heading in `CHANGELOG.md` that has no tag, on the first
   commit of `main` (first-parent history up to the CI-green commit) whose `CHANGELOG.md` holds
   the heading. Several versions squashed into `main` between runs are all tagged, in order;
   an existing tag is never moved or deleted (a plain push, no force). The push uses the
   deploy key in `STABLE_DEPLOY_KEY`.

### promote-stable

1. Removed together with the `stable` branch it moved. Callers pin a full commit SHA with the
   version in a comment (`@<sha> # vX.Y.Z`), as before `v0.0.15`; the commit of a version is the
   one its tag points to. Callers still on `@stable` keep the last commit the branch pointed at
   (`v0.0.16`) until they move to a pin.

### auto-reviewer

1. The repository's own caller pins the `v0.0.16` commit with the old file name
   (`auto-reviewer-shared.yaml@<sha> # v0.0.16`); a follow-up change moves it to `v0.0.17`.
   The README caller examples pin `shared-auto-reviewer.yaml` the same way.

## v0.0.16 - 2026-11-16

### auto-reviewer-shared

1. A review that no CI run triggered (a review request, a dispatch) shows `ci` as
   `0 sec`. Before, the publish job asked the API for the run's start without
   `actions: read`, the read failed, and the footer showed the agent step alone, without
   the `ci` and `model` labels. The publish job no longer calls the API for it.

## v0.0.15 - 2026-11-15

### promote-stable

1. New workflow: after a green CI run on `main` it fast-forwards the `stable` branch to
   that commit when the newest `CHANGELOG.md` version there differs from the one at
   `stable`; a manual dispatch promotes the tip of `main` or a given commit of `main`. It
   never moves `stable` back and pushes with the deploy key in `STABLE_DEPLOY_KEY`.

### auto-reviewer-shared

1. For a caller on a branch (`@stable`) the Used footer shows `# vX.Y.Z` linked to the
   commit the branch resolved to: the newest `CHANGELOG.md` heading at `job.workflow_sha`.
   A failed read keeps the branch name. Commit pins and tags behave as before.
2. The Used footer shows two durations: `ci`, the whole path from the start of the CI run
   that triggered the review (of the reviewer run for a review request or a dispatch) to
   the publication, and `model`, the agent step. Without a readable start the footer
   keeps the agent step alone. History readers accept both forms.
3. The published review opens with the heading `## Readiness: <value>` in place of the
   `Readiness: **<value>**` line. Headings follow one rule in both comment kinds: `##`
   titles the comment, `###` a visible section, `####` a section inside Details. The
   completion step updates either public form.
4. The merged summary's Review usage table: Model and Effort are one column in a code
   span, the durations are two columns (`CI time`, `Model time`), measured values are
   code spans, and the Mean and Measured rows are gone. The Total row stays bold.

### auto-reviewer

1. The repository's own caller and the README caller examples reference `@stable`.

## v0.0.14 - 2026-11-15

### auto-reviewer

1. The repository's own caller and the README caller examples pin the `v0.0.13` commit
   (`@d431253a764823c2414bf51e496b8a8c65adef78 # v0.0.13`). The reusable workflow is
   unchanged.

## v0.0.13 - 2026-11-15

### auto-reviewer-shared

1. `review-changed-head` defaults to `true`: after a clean review a new head is reviewed
   again when the PR's own diff changed. A merge of the base branch alone is still
   skipped; a caller restores the earlier behavior with `review-changed-head: false`.
2. The Used footer of a caller pinned to a commit shows `# vX.Y.Z` in place of the SHA:
   the version comment of the caller's `uses:` line, linked to the pinned commit. The
   review job reads the caller file at the running commit and accepts the comment only
   when the newest `CHANGELOG.md` heading at the pinned commit names the same version; a
   missing or malformed comment, a mismatch, a tag or branch pin, or a failed read keeps
   the ref. Summaries read both forms of the footer.

## v0.0.12 - 2026-11-15

### Tests

1. `tests/test_skl_x_live.py` installs cr-request through the real `Install cr-request
   skill` step and the real `skl-x`, then compares the installed directory with `git
   archive` of the same ref: the newest release tag and the full SHA of `v0.0.10`
   (`plugins/aw/skills/` layout). It runs only with `AUTO_REVIEWER_LIVE=1`; the new
   `skl-x live install` workflow sets it weekly, on manual dispatch and on pull requests
   that change the install step.

## v0.0.11 - 2026-11-15

### AGENTS.md

1. Rule 9: Actions secrets stay in each consumer repository, because the sentimony
   organization is on GitHub Free, where organization secrets do not reach private
   repositories.
2. Rule 10: `invalid header field value for "Authorization"` from `gh` in a job means a
   malformed secret value, not missing permissions. No workflow changes.

## v0.0.10 - 2026-11-15

### auto-reviewer-shared

1. Callers pin the reusable workflow to a full commit SHA with the version in a comment
   (`@<sha> # vX.Y.Z`) and no longer wait for a tag. The README examples, this
   repository's caller and the rules in `AGENTS.md` follow; the workflow is unchanged.

## v0.0.9 - 2026-11-15

### auto-reviewer-shared

1. The "Resolve verified review threads" job gets `REVIEWER` in its environment. Without
   it the job failed with `KeyError: 'REVIEWER'` whenever a clean review left an earlier
   thread to resolve, and the `Auto Reviewer` status turned to failure with "Review
   actions remain pending". A test now checks that every step reading `REVIEWER` has it.
2. The README's secret steps add that a private repository of a personal account needs a
   classic PAT of `yngwald` with `repo` scope.

## v0.0.8 - 2026-11-15

### auto-reviewer-shared

1. The README's "Configure Actions secrets" steps open with how to create the
   `AUTO_REVIEWER_YNGWALD` value for a new `sentimony` repository: a fine-grained PAT of
   `yngwald` owned by `sentimony`, limited to that repository with Pull requests and Issues
   set to Read and write, approved by the org owner, and checked with `gh api user`.

## v0.0.7 - 2026-11-12

### auto-reviewer-shared

1. The review body's closing lines are deterministic. `Add review duration` drops any
   trailing `Reviewed with:` and `Next step:` lines the model wrote and appends the
   canonical signature (workflow ref, skill version, measured duration, usage) itself, so a
   missing or malformed trailer no longer fails Publish with "The review body does not end
   with the signature and Next step lines". A valid model `Next step` is kept; otherwise it
   is derived from the Summary table and readiness (`/verify -> /finalize squash` only for
   a plain Ready with no findings, else `/cr-received PR #<n>`). The published format is unchanged. Fixes #11.
2. Missing `</details>`: a Details block the agent opened but did not close is closed by the
   same step before the closing lines.
3. One retry: `Pre-validate review draft` runs the publish job's own review-actions validator
   (one shared definition) and a Details/readiness/Summary table check on the draft. On any
   error it writes `.auto-reviewer/retry-error.txt` and a second `claude-code-action` run
   (same prompt, which tells it to fix only the listed errors in the existing files) repairs
   the draft; the closing lines, usage (summed over both runs) and inline comments are then
   produced again. Publish validation is unchanged and still decides.

### Repository

1. This repository's caller `auto-reviewer.yaml` now targets `auto-reviewer-shared.yaml@v0.0.7`.

## v0.0.6 - 2026-11-12

### auto-reviewer-shared

1. New input `reviewer` (default `yngwald`) replaces every hard-coded reviewer login: the
   gate, review-request filter, concurrency group, thread resolver, merged summary and the
   token-owner check.
2. New optional secret `AUTO_REVIEWER_TOKEN`; `AUTO_REVIEWER_YNGWALD` is now optional.
   The token is `AUTO_REVIEWER_TOKEN` when set, else `AUTO_REVIEWER_YNGWALD`; the gate (and
   the merged summary) fails with a clear message when neither is set.
3. New inputs `required-ci-jobs` (newline- or comma-separated), `skippable-ci-jobs`,
   `ci-events` (default `push,workflow_dispatch`) and `ci-workflow` (default `ci.yml`);
   `required-ci-job` is no longer required, and the gate fails when no job is named. Job
   names may now contain spaces, dots, commas (in newline-separated lists), parentheses and slashes.
4. New opt-in input `review-changed-head` (default `false`): a new head after a clean
   review is reviewed when the PR's own diff changed since the last reviewed head, and
   skipped when only the base branch moved. The round limit still applies.
5. The contract checker accepts any CI job name, several `--required-ci-job` values and
   either CI job input, and requires one of the two reviewer token secrets. The README
   gains a caller example for another reviewer account.
6. All changes are backward compatible: callers of `v0.0.5` need no edits.

## v0.0.5 - 2026-11-10

### auto-reviewer-shared

1. The review actions script is defined once: `Complete review actions` reuses the
   `Publish review actions` script through a YAML anchor, and `PHASE` still selects
   PREPARE or COMPLETE behavior. This alone removes 472 lines; the whole release shrinks
   the workflow from 2852 to 2210 lines.
2. The helpers shared by the merged summary and the review actions scripts (API access,
   ledger validation, thread lookup, disposition markers and the review footer patterns) are
   defined once: a `Write review helpers` step writes them as a module to `$RUNNER_TEMP`, and
   both scripts import it and call `configure()`.
3. The ledger lists repository issues once per run instead of once per accepted deferred
   finding.
4. `Validate review body` parses the Summary table and readiness once, in the renderer,
   with the same strict row grammar. The inline comments and review actions JSON are
   checked for token-like strings only after decoding, and invalid JSON now sets a failure
   status.
5. The review job installs cr-request with `skl-x@latest` from the same released tag or
   `REVIEW_SKILLS_REF` commit, instead of fetching the repository with git; the installed
   skill must still be a plain directory with no symbolic links.
6. Smaller cleanups: one failure reporter shared by the publish and complete jobs, no
   duplicate `is_positive`/`nonempty` helpers or nested `datetime` import, and one
   `Reviewed with:` prefix pattern in the merged summary. Unused imports, the unread
   `ledger_outcome` output, a no-op `mkdir`, a repeated `export` and a second fetch of the
   published review after `guard()` are gone, and the renderer defines its Readiness
   pattern once.
7. The review work directory is `.auto-reviewer/` instead of `.auto-review/`; a PR that tracks
   files in `.auto-reviewer/` fails the review job.
8. Tests no longer keep the v0.0.2 contract snapshot, and the four thread badge styles share
   one test. The README caller examples are collapsible sections.

## v0.0.4 - 2026-11-10

### auto-reviewer-shared

1. Breaking: the reusable workflow moved from `auto-reviewer.yaml` to
   `auto-reviewer-shared.yaml` and is named `Auto Reviewer (Shared)`. Callers update the
   path in `uses:`.
2. Breaking: the legacy `pr_number` input is removed; manual dispatch passes `pr`.
3. The review job installs the latest Claude Code before the review action and records the
   installed version.
4. Reviews lead with readiness, link the workflow and skill versions in the footer, use
   concentric circles for severity, and keep quoted code and unmatched backticks intact.

### Repository

1. This repository's caller `auto-reviewer.yaml` (`Auto Reviewer`) replaces
   `self-auto-reviewer.yaml` and targets `auto-reviewer-shared.yaml@v0.0.4`.

## v0.0.3 - 2026-11-09

### auto-reviewer

1. Breaking: the secret input `YNGWALD_PR_TOKEN` is renamed to `AUTO_REVIEWER_YNGWALD`.
   Callers update both the version pin and the input key.
2. Review cycle summaries are compact, usage totals are formatted, and the footer names the
   called workflow reference in separate code spans.

### Repository

1. The self-review caller is named `Self Auto Reviewer`.
2. Workflow tests and fixtures moved from `scripts/` to `tests/`.

## v0.0.2 - 2026-11-09

### auto-reviewer

1. Review footers are formatted, and earlier review history is preserved.

### Repository

1. Self review: `self-auto-reviewer.yaml` reviews this repository's PRs with
   repository-specific credentials.
2. CI no longer runs on tag pushes.

## v0.0.1 - 2026-11-09

### auto-reviewer

1. First release of the reusable Auto Reviewer workflow: a cr-request PR review posted as
   yngwald after green CI, with caller CI adapters and configurable automatic round limits.
2. The transport contract (`AUTO_REVIEWER_TRANSPORT.md`) defines the review draft, ledger
   and integration contracts.

### Repository

1. CI validates the reusable workflow contract offline.
