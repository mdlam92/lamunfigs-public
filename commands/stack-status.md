---
description: Summarize my open GitHub PR stacks, checks, reviews, and merge blockers
---

Use the GitHub repository for the current checkout, or the `OWNER/REPO` supplied in `$ARGUMENTS`. If the repository is ambiguous, ask which one. Requires authenticated `gh`.

1. List open PRs with `gh pr list --repo OWNER/REPO --state open --limit 100 --json number,title,url,author,baseRefName,headRefName,headRepositoryOwner,isCrossRepository,isDraft,mergeStateStatus,reviewDecision,statusCheckRollup`. Find the current login with `gh api user --jq .login`. If the result reaches the limit, use API pagination before treating it as complete.
2. Include PRs authored by that login and their open ancestor PRs. Connect a child to a parent only when its base branch matches the parent's head branch in the same repository. Confirm ambiguous edges, especially fork PRs, before calling them part of a stack. If native GitHub stack metadata is available, distinguish it from branch dependencies.
3. Report each stack bottom-up, most relevant first. Make one table per stack with linked PRs, draft state, checks, review status, and merge blockers. Use `gh pr checks` for individual PRs if check details are missing. Distinguish pending checks from failures and unknown status from clean status.
4. Summarize what blocks landing and who needs to act if GitHub identifies an owner. Note apparently stale PRs only when there is evidence. Do not modify or close PRs, rerun jobs, or send messages.
