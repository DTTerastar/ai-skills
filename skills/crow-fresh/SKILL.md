---
name: crow-fresh
description: Watch Crow CI pipelines so you never report a build as pending, running or failing after it has finished. Use when the user says "crow fresh", when you have pushed a commit or opened a PR in a repository that builds on Crow CI (including TestFlight and other deploy pipelines), or when you need to wait for a Crow pipeline and read why it failed.
---

# Crow fresh

A Crow pipeline finishes without telling you. After you push or open a PR, wait on it instead of guessing, or asking the user, whether it passed. Everything here is read-only.

## Setup

The command is `crow`. It is distributed as `crow-cli` (the release asset is `crow-cli_<version>_<os>_<arch>.tar.gz`), so search for either name. `crow --version` shows whether it is installed.

It reads a server URL and token from the environment. Never print them or write them into a file:

```sh
export CROW_SERVER=https://crow.example.com   # no trailing slash
export CROW_TOKEN=...                         # a user token, from Crow's account settings
export CROW_DISABLE_UPDATE_CHECK=1            # keeps the update notice out of scripts
```

Commands take `owner/repo` (or the numeric repo ID). Use the first of these that is available.

## 1. `crow mcp`, if it is registered as an MCP server

`crow mcp` serves Crow over stdio, and its tools are the simplest option:

- `wait_for_pipeline`: waits until a pipeline finishes and returns its summary. With no arguments it waits for the pipelines of the checkout's HEAD commit, including ones not created yet, so call it right after `git push`. Otherwise give `repo` and `number`, or a `url`, and optionally `timeout_seconds`.
- `get_pipeline`: status with failed steps first. `get_step_logs`: the tail of a step's log, or a grep; it defaults to the first failed step.
- `list_pipelines`: recent pipelines of a repository.

Restart and cancel tools only exist if the server was started with `--allow-write`. Register it with your agent as `crow mcp`; a `crow server add` config file can name several instances.

## 2. The `crow` CLI

Find the pipeline for your push:

```sh
R=owner/repo
crow pipeline ls $R --limit 5 -o json | jq -r '.[] | "\(.number) \(.status) \(.event) \(.ref) \(.commit[:8])"'
```

Match it by `commit` (the head SHA) or `ref`: `refs/pull/<n>/merge` for a PR, `refs/heads/main` for a push to main. A new push can take a few seconds to appear, and `--limit` only reaches back that far. A PR edit or label change starts a separate pipeline (`pull_request_edited`, and so on). Label-triggered pipelines, such as a TestFlight build, only run while the PR is open.

There is no follow mode, so poll. This prints one line per step change and stops at a terminal status. Errors reach stdout, so a broken watch is not a silent one:

```sh
N=698   # the pipeline number
prev=
while :; do
  cur=$(crow pipeline ps $R $N -o json | jq -r '.[] | "\(.name) \(.state)"' | sort)
  comm -13 <(printf %s "$prev") <(printf %s "$cur"); prev=$cur
  crow pipeline show $R $N -o json | jq -e '.[0].status | IN("pending","running") | not' >/dev/null && break
  sleep 20
done 2>&1
crow pipeline show $R $N -o json | jq -r '.[0] | "\(.number) \(.status)"'
```

Stop on a terminal status (`success`, `failure`, `error`, `killed`, `declined`), not on the first failed step: later steps may still be running. If the command cannot reach Crow (empty output, 401), say so rather than treating it as a pass. `show -o json` returns an array.

Read a failure by step name or number:

```sh
crow pipeline ps $R $N -o json | jq -r '.[] | select(.state != "success") | "\(.pid) \(.name) \(.state)"'
crow pipeline log show $R $N <step-name> | tail -50
```

## 3. The HTTP API, with `curl`

If `crow` is not installed. The API lives under `/api/v1/`; `/api/...` returns the web UI's HTML.

```sh
crow() { curl -sS -H "Authorization: Bearer $CROW_TOKEN" "$CROW_SERVER/api/v1/repos/$REPO/$1"; }
REPO=$(curl -sS -H "Authorization: Bearer $CROW_TOKEN" "$CROW_SERVER/api/v1/repos/lookup/owner/repo" | jq .id)
crow pipelines | jq -r '.[:5][] | "\(.number) \(.status) \(.event) \(.ref) \(.commit[:8])"'
crow pipelines/$N | jq -r '.status, (.workflows[] | .children[] | "  \(.name) \(.state)")'
crow pipelines/$N | jq -r '.workflows[] | .children[] | select(.state != "success") | "\(.id) \(.name)"'
crow logs/$N/<step-id> | jq -r '.[].data | @base64d' | tail -50   # the step's id, not its pid
```

Poll `crow pipelines/$N` with the same loop as above.

## Whichever you used

Read the log before saying why a pipeline failed. A step that fails the same way on `main` is a pre-existing failure: compare with the latest `refs/heads/main` pipeline before blaming your change, and say what you compared.

Crow also reports each pipeline to GitHub as a check. `gh pr checks <n>` exits with code 8 while any check, such as an unrelated review bot, is still pending. That is not a Crow failure.
