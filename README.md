# ai-skills

Public skills for Claude Code and Codex in Paseo.

## Manager

Ask Codex to “be a manager” in a repository. [Manager](skills/manager/SKILL.md) tracks open GitHub issues and PRs, recommends what to tackle next, delegates coding to Sol or Opus, and manually tests changes before bringing you final decisions. Say “use Opus” or “use Sol” to switch workers for new assignments.

To install, ask Codex:

```text
Use $skill-installer to install skills/manager from DTTerastar/ai-skills.
```

## gh-tail

Install the Claude Code plugin from the marketplace:

```
/plugin marketplace add DTTerastar/ai-skills
/plugin install gh-tail@dtterastar-skills
```

The plugin has one skill, `keep-it-fresh`. Tell the agent "keep it fresh" and it keeps commands
running under Claude Code's Monitor tool for the things it has told you are waiting on you, so it
stops saying a PR needs you after you merged or closed it. Each change arrives as one line.

The skill uses [gh-tail](https://github.com/KimNorgaard/gh-tail) for GitHub: PR and issue comments,
reviews, approvals, merges, releases, deployments, and CI checks as they finish, including external
CI such as Crow CI that reports to GitHub. It also says how to write a watch for any other tool.

It needs a gh-tail release newer than 0.3.0 on each machine, for the `check` kind:

```sh
gh extension install KimNorgaard/gh-tail
```

## Paseo Fresh

[Paseo Fresh](skills/paseo-fresh/SKILL.md) lets a Codex agent in Paseo follow a pull or merge request between turns. Ask it to “keep this PR fresh” and give it the PR URL. New comments, reviews, checks, and closure return to the same conversation. The skill requires Paseo’s change-request subscription tools. Deployment updates are visible when a provider posts them as a PR check or comment.

To install, ask Codex:

```text
Use $skill-installer to install skills/paseo-fresh from DTTerastar/ai-skills.
```

## Crow Fresh

[Crow Fresh](skills/crow-fresh/SKILL.md) teaches an agent to watch a Crow CI pipeline after a push or PR: wait for it with `crow mcp`, the `crow` CLI (distributed as `crow-cli`) or the HTTP API, and read a failed step's log. It needs `CROW_SERVER` and `CROW_TOKEN` in the environment.

To install, ask Codex:

```text
Use $skill-installer to install skills/crow-fresh from DTTerastar/ai-skills.
```

## License

MIT
