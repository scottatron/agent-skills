---
name: pr-delivery
description: "Carry a pull request through review and CI until it is ready to merge. Use when opening or updating a PR and the task expects the agent to handle reviewer feedback, review threads, and checks."
---

# PR delivery

Own the pull request until it is ready to merge. Opening it starts the work; do not merge it unless the user explicitly asks.

## Start with the current PR state

- Follow repository instructions, contribution guidance, and PR templates.
- Identify the repository, base and head branches, PR URL, and latest head commit.
- If the user asked to open a PR and one does not exist, create it on the intended base branch.
- Inspect the PR's mergeability, review decision, submitted reviews, all inline review threads, and checks before making changes.

## Keep iterating

1. Watch for new reviews, replies, thread updates, and check results — but only arm a watcher when something is actively in flight (running checks or freshly requested reviewers on a non-draft PR); otherwise report the specific blocker instead of polling an idle PR. Prefer host notifications or watch tools, and bound watcher duration so an idle PR surfaces as a blocker rather than spinning indefinitely. Pin every watcher to the current `headRefOid`, stop or replace any prior watcher before pushing a new commit or re-arming, and monitor `reviewThreads` (unresolved count plus thread/comment IDs and update timestamps), `reviews.totalCount`, `statusCheckRollup`, `reviewDecision`, and `mergeStateStatus` — never `state`/`reviewDecision`/`mergeStateStatus` alone, because new threads, replies, comment edits, or reviews go undetected while `reviewDecision` is already `CHANGES_REQUESTED`. Wake immediately on any new unresolved thread, comment reply or edit, incremented review count, failed check, all checks for the pinned SHA completing, head SHA change, or `APPROVED` + `CLEAN`. Otherwise, wait between checks and avoid tight polling or repeated reviewer pings.
2. Read each review and the full conversation in each inline thread. Make requested changes that fit the task and repository conventions. If feedback is ambiguous or conflicts with other requirements, ask for clarification instead of guessing.
3. Reply to every review thread with what changed or a clear explanation of how the concern was handled. After the concern is addressed and the reply is posted, resolve the thread and verify it is resolved. Do not resolve disputed or unaddressed feedback just to make the PR look clean. Address top-level review requests too; they do not have inline threads to resolve. Once all findings are pushed and resolved, re-query submitted reviews and request re-review from every reviewer whose latest decisive review is `CHANGES_REQUESTED` (and notify any external review trigger, such as a team review thread, if used) so the PR does not sit silently blocked.
4. Commit and push only the intended changes, using repository conventions. Do not force-push. After every push, record the new head SHA and wait for all checks for that SHA to finish. A green result for an older SHA does not count.
5. If any check fails, inspect its output, fix the underlying issue, and push a new commit. Then check every result for the new SHA again. Do not disable checks or weaken validation just to get a green result.
6. Recheck reviews and threads after checks finish; reviewers may have added feedback while CI was running. Repeat this loop when there is new feedback or a new commit.

## GitHub details

Use a full review-thread view that includes resolution state, such as GraphQL reviewThreads, and resolve each addressed thread with the thread-level API or an available tool. A REST list of inline comments alone does not reliably show whether threads are resolved. Check both commit status contexts and Actions check runs for the exact head SHA; a combined commit status can omit check runs.

## Finish only when ready to merge

Confirm the latest head SHA is unchanged and the hosting service reports the PR as mergeable with no conflicts. Confirm all applicable checks for that SHA succeeded, every review thread has a reply and is resolved, all requested changes are addressed, and any required approvals or branch-protection conditions are satisfied. Do not call a draft PR ready to merge.

If a reviewer, maintainer, unavailable check, permission, or required approval is blocking progress, keep the PR open and report the specific dependency. Do not claim the PR is ready while anything remains pending. If the environment cannot keep monitoring active, report the current state and what event must happen before continuing; resume the loop when it does.
