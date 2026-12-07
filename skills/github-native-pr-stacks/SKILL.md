---
name: github-native-pr-stacks
description: "Inspect, create, or repair GitHub native stacked-PR membership when branch ancestry and the UI stack count disagree."
---

# GitHub native PR stacks

Native stack membership is separate from git ancestry. Use the preview API when creating a stack or when GitHub shows the wrong stack count.

## Inspect

```bash
gh api \
  -H 'Accept: application/vnd.github+json' \
  -H 'X-GitHub-Api-Version: 2026-03-10' \
  'repos/OWNER/REPO/stacks?pull_request=123'
```

Record each PR's `baseRefName`, `headRefName`, head SHA, and remote branch head. Verify every child commit descends from the preceding head. The stack-list response may omit per-PR bases; get those and draft status from `gh pr view --json baseRefName,headRefName,headRefOid,isDraft`.

## Repair branches first

For a linear stack A → B → C, each child must have:
- Base ref equal to the preceding PR's head ref.
- The preceding head as an ancestor.

Rebase parent to child only when needed, preserve old remote head SHAs, and use force-with-lease only after an authorized rebase. Do not rewrite already-correct branches.

## Native metadata

PRs already in a native stack may reject ordinary base changes. Record membership, then dissolve stale stacks only when needed:

```bash
gh api -X POST \
  -H 'Accept: application/vnd.github+json' \
  -H 'X-GitHub-Api-Version: 2026-03-10' \
  repos/OWNER/REPO/stacks/STACK_NUMBER/unstack --silent
```

Patch bases after unstacking:

```bash
gh api -X PATCH repos/OWNER/REPO/pulls/123 -f base=parent-branch
```

Create the stack with PR numbers ordered bottom to top:

```bash
gh api -X POST \
  -H 'Accept: application/vnd.github+json' \
  -H 'X-GitHub-Api-Version: 2026-03-10' \
  repos/OWNER/REPO/stacks \
  -F 'pull_requests[]=101' \
  -F 'pull_requests[]=102' \
  -F 'pull_requests[]=103'
```

Use uppercase `-H` for headers and typed `-F` for PR numbers. Lowercase `-f` sends strings; the stack API rejects them with HTTP 422 because the array requires integers. Draft PRs are supported.

## Verify

Query the new stack filtered by its bottom PR. Confirm:
- Expected bottom-to-top PR order and stack base.
- Each PR's base, open/draft state, head ref, and SHA.
- Remote branch heads are unchanged unless an intentional rebase was required.
- Each PR diff contains only its layer; existing focused verification at the stack tip still applies.

Never create an artificial stack across independent changes merely to increase the count. Preserve bot-generated PR-body sections when updating descriptions.
