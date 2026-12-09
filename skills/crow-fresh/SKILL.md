---
name: crow-fresh
description: Watch Crow CI pipelines from the Crow API so you never report a build as pending, running or failing after it has finished. Use when the user says "crow fresh", when you have pushed a commit or opened a PR in a repository that builds on Crow CI (including TestFlight and other deploy pipelines), or when you need to wait for a Crow pipeline and read why it failed.
---

# Crow fresh

A Crow pipeline finishes without telling you. After you push or open a PR, watch it with a command under Claude Code's Monitor tool (or a background shell) instead of guessing, or asking the user, whether it passed. Reading Crow is read-only.

## Setup

The API needs a server URL and a token, kept in the environment and never printed or written into a file:

```sh
export CROW_SERVER=https://crow.example.com   # no trailing slash
export CROW_TOKEN=...                         # a user token, from Crow's account settings
```

The API lives under `/api/v1/`. `/api/...` returns the web UI's HTML. Find the repo's numeric ID once:

```sh
curl -sS -H "Authorization: Bearer $CROW_TOKEN" "$CROW_SERVER/api/v1/repos/lookup/OWNER/REPO" | jq .id
```

## Find the pipeline

```sh
REPO=7   # the ID from lookup
crow() { curl -sS -H "Authorization: Bearer $CROW_TOKEN" "$CROW_SERVER/api/v1/repos/$REPO/$1"; }
crow pipelines | jq -r '.[:5][] | [.number, .status, .event, .ref, .commit[:8]] | @tsv'
```

Match the pipeline to your push by `commit` (the head SHA) or by `ref`: `refs/pull/<n>/merge` for a PR, `refs/heads/main` for a push to main. A new push can take a few seconds to appear. Pipelines a PR edit or label change starts (`pull_request_edited`, `pull_request_labeled`) are separate runs. Label-triggered pipelines, such as a TestFlight build, only run while the PR is open.

## Watch it

Wait until the pipeline leaves `pending` and `running`, then print the result once. Errors reach stdout, so a broken watch is not a silent one.

```sh
N=698   # the pipeline number
while s=$(crow pipelines/$N | jq -r .status) && [ "$s" = pending -o "$s" = running ]; do sleep 30; done 2>&1
crow pipelines/$N | jq -r '.status, (.workflows[] | .name + " " + .state, (.children[] | "  " + .name + " " + .state))'
```

For one line per change instead of one at the end, poll and print only new lines. A step shown as `running` moves to `success`, `failure`, `killed`, `skipped` or `error`:

```sh
prev=
while :; do
  cur=$(crow pipelines/$N | jq -r '.workflows[] | .children[] | "\(.name) \(.state)"' | sort)
  comm -13 <(printf %s "$prev" ) <(printf %s "$cur") ; prev=$cur
  crow pipelines/$N | jq -e '.status | IN("pending","running") | not' >/dev/null && break
  sleep 20
done 2>&1
```

Stop on a terminal status (`success`, `failure`, `error`, `killed`, `declined`), not on the first failed step: later steps may still be running. If the command fails to reach Crow (empty or non-JSON output, HTTP 401), say so rather than treating it as a pass.

## Read a failure

Each step has an `id`, which is not its `pid`:

```sh
crow pipelines/$N | jq -r '.workflows[] | .children[] | select(.state != "success") | "\(.id) \(.name) \(.state)"'
crow logs/$N/<step-id> | jq -r '.[].data | @base64d' | tail -50    # each line's data is base64
```

Read the log before saying why it failed. A step that fails the same way on `main` is a pre-existing failure: compare with the latest `refs/heads/main` pipeline before blaming your change, and say what you compared.

## Also check GitHub

Crow reports a pipeline back to GitHub as a check. `gh pr checks <n>` exits with code 8 while any check, such as an unrelated review bot, is still pending. That is not a Crow failure.
