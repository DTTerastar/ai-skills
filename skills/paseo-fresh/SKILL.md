---
name: paseo-fresh
description: Keep pull requests and merge requests fresh with Paseo. Use when the user wants PR feedback, reviews, checks, or merge status followed between turns, including “keep it fresh” for PRs.
---

# Paseo Fresh

Use Paseo’s change-request subscriptions to bring review activity back to the agent that owns the work. The subscription follows one PR or MR on a supported forge. It can report a preview deployment if the provider publishes it as a PR check or comment. A standalone deployment needs its own event source.

## Start watching

Call `mcp__paseo__subscribe_change_request` once for each full PR or MR URL, for example:

```json
{"url":"https://github.com/OWNER/REPO/pull/123"}
```

Check each response for `subscribed: true` before reporting coverage. Read the returned state. When picking up an existing review, read any open threads and current comments once so feedback from before registration is covered. If the subscription tool is unavailable or registration fails, tell the user which requests lack coverage.

After handling current work, finish the turn. Paseo delivers future events to this conversation and can wake the agent between turns. An active subscription needs no terminal process, heartbeat, or repeated status queries.

## Handle an update

Use the event URL to read the full comment, review, or failing check. Match checks to the relevant commit. Recognize bot build notices and your own replies by their content or IDs, especially when you share the user's forge identity.

Follow the user's standing request. If they asked for updates, report the change. A single delivery can include feedback and a merge together. Check what landed before deciding whether a follow-up is needed.

When asked to resolve feedback, evaluate each automated finding against the current code. Trace the inputs and conditions that could cause the reported failure. If its premise is wrong, explain why in the review thread. For a reachable defect introduced by the PR, fix the underlying cause, even if that touches several files. If a sound fix would substantially expand the PR's scope, explain the tradeoff to the owner before changing the design. Avoid a local workaround just to satisfy the reviewer.

If the risk is credible but depends on a hypothetical condition and the proper fix requires architectural work, add or update one entry in the affected repository's `docs/technical-debt.md`. Create the file on the first such entry. Describe the trigger, consequence, why a local patch would be brittle, and what evidence or planned change would justify revisiting it. Link the review thread.

Verify and push accepted changes, then close addressed threads. Apply the same judgment to subsequent automated comments.

When the user stops a watch, call `mcp__paseo__unsubscribe_change_request` with the same URL. Unsubscribing discards queued updates. Treat a merge or closure as the end of that PR’s work once any feedback delivered with it has been handled. Subscribe separately to a follow-up PR.
