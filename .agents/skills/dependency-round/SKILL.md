---
name: dependency-round
description: >-
  The regular dependency update across a Dynamic Agents workspace (dev-agents, dev-gates), end
  to end: npm packages and peer ranges, the Claude Code and Codex versions the harnesses are
  verified against, which model each family (opus, sol, luna) resolves to, the devkit, the
  scaffolder's pins and the installed skills, in the order they depend on each other, with what
  each pull request has to say. Use when asked for a dependency round, a weekly update, to
  update packages across the train, to take a new Claude Code or Codex version, or to check
  whether a newer model is out and move a family to it.
---

# A dependency round

A round brings every repository of a workspace up to date, in one pull request per repository.
It changes versions, and only the code a new version forces. An improvement noticed on the way
is a pull request of its own.

**A round never bumps a package's own version.** What it changes reaches npm in a release, which
is a separate pull request a person asks for, and the `releases` skill says what bump it takes.
Say in the round's pull request which bump it will need, and why.

**Open the pull requests and stop there.** The merges are the owner's. The `pull-requests` skill
has the review.

`dev-agents` takes every step below, in this order. `dev-gates` takes "Packages", "The devkit"
and "Skills".

## Before touching a manifest

1. `npm run sync` at the workspace root, then a branch, or a worktree, per repository from its
   `origin/main`. Somebody else may be working in the same checkouts.
2. `npm outdated` in each repository.
3. **Read what changed before taking it**: the changelogs of `agents`, `@cloudflare/think`,
   `@cloudflare/computer`, `@cloudflare/sandbox`, `ai` and `wrangler` from the installed version
   to the new one. The train is written against their internals as much as their types, so a
   green suite is not the whole answer. A change that removes a workaround here is worth saying.

## Packages

Upstream first, among the repositories the workspace's own `AGENTS.md` lists. In dev-agents that
is g2a-protocol, agents-core, agents-harnesses, agents-plugins, then create-dynamicagents. A
repository both workspaces hold, such as g2a-protocol, takes one pull request and not one from
each.

- `npm run verify:peer-ranges -- --latest`, where a repository has it, names a release outside a
  peer range. The `releases` skill says when a range widens and when its floor moves.
- **When a peer moves in more than one repository**, push every repository's change at once.
  Downstream stays red until its upstream merges, and then takes a commit that only re-locks.
- `npm install` leaves a `#main` git ref on the commit it was locked to. `npm update <package>`
  moves it.
- Where wrangler moved, `npm run types`, and commit the `worker-configuration.d.ts` it writes.
- Some versions are held back on purpose. Each repository's `AGENTS.md` says which and what
  would lift it, `vitest`'s major in agents-core's and Node's in dev-agents' among them. Check
  whether the reason still holds; do not lift one on a green suite alone.
- `npm run check` and `npm test` in every repository touched.

## Claude Code and Codex

In agents-harnesses, whose `AGENTS.md` has the procedure under "Updating Claude Code" and
"Updating Codex":

```bash
npm run probe:claude-code    # the registry's latest; stops if it is already the verified version
npm run probe:codex
```

**Compare the Claude families in the report with the page before recording**, as "Model families"
says: Claude Code's version is what moves them, so recording it is what accepts the move.

A probe that passes is then run again with `-- --record`, and what it writes is committed. Its
report of what changed goes in the pull request. A probe that fails leaves the pin where it is,
and the pull request says which check failed.

## Model families

A deployment names a family, such as `opus` or `sol`, and the packages decide which model that
is. **The model comes from the page and the check from the probe**: read the page each round,
rather than answer from memory, since a model may be newer than anything a session knows.

| family | read | what moves it |
| --- | --- | --- |
| OpenAI's: `astra`, `sol`, `terra`, `luna` | "Featured models" in https://developers.openai.com/api/docs/models.md | an edit to `CODEX_MODELS`, in agents-harnesses' `src/models/openai.ts` |
| Claude's: `opus`, `sonnet`, `haiku`, `fable` | "Version history" in https://code.claude.com/docs/en/model-config.md | the Claude Code version alone, so nothing to edit |

For an OpenAI family whose newest model is not the one in `CODEX_MODELS`:

1. **AI Gateway serves it**: `https://developers.cloudflare.com/ai/models/openai/<id>/index.md`
   answers `200`. ChatGPT can have a model before the API does, and until the gateway has it the
   family stays.
2. Edit the entry, and run `npm run probe:codex -- <verified version> --record`. It fails on a
   model the pinned Codex does not list, which means that the Codex version has to move first.
3. With `CLOUDFLARE_ACCOUNT_ID` and `AI_GATEWAY_TOKEN` in the environment,
   `npm run probe:codex -- <verified version> --live` runs every family through AI Gateway. Name
   the version, or it runs the registry's latest instead of the one deployments install. It is
   the only check that the gateway serves them, so without the credentials the pull request says
   it was not run.

For a Claude family, compare the page with the families the probe's report names. When the page
has a newer one, it says which Claude Code version brings it. AI Gateway has to serve each model
the report names before that version is recorded, because a refused model fails the run:
`https://developers.cloudflare.com/ai/models/anthropic/<id>/index.md` answers `200`, with the id
as the catalogue spells it, `claude-opus-5.6` for `claude-opus-5-6`.

**When a page cannot be read, or it and the probe disagree, the mapping stays**, and the pull
request says why. For a Claude family that means the Claude Code version stays, when the new one
would move it. A family that OpenAI adds or retires is a change to what a deployment may
write, so report it and leave the decision to the owner.

A move changes the model of every deployment that takes the release, conversations already open
included. So the pull request names it, `sol: gpt-6.1-sol → gpt-6.2-sol`, and so do the release's
notes.

## The devkit

`@dynamicagents/devkit` moves in every repository that runs it, in the same round, so that the
train gets one verdict. dev-agents' `AGENTS.md` says under "The devkit" what a fix to a checker
costs.

## The scaffolder's pins

create-dynamicagents' `src/train.ts` holds what a new project starts on: the train's ranges, the
peers, the toolchain, the CLI versions, and the GitHub CLI with its checksum. Its comments say
which of them move together. A CLI version moves there only once a release of agents-harnesses
carries it. The GitHub CLI's checksum is the `linux_amd64.tar.gz` line of its release's
`checksums.txt`.

## Skills

The `superproject` skill has the commands, under "The skills a workspace installs". The updated
copies and `skills-lock.json` are the workspace's own pull request.

## What each pull request says

- What moved, and what a reader should know from the changelogs. Not the version table: the diff
  has it.
- The probes' reports, and any family that moved.
- What was left behind, and the reason.
- What was not run, live probes included.
- The bump its release will need.

A deployment takes the round once it is released, on its own schedule, and its own `AGENTS.md`
says how.
