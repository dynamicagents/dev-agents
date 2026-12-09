---
name: releases
description: >-
  Whether a change to a published dynamicagents package is a patch or a minor, and how a release
  goes out. On 0.x a minor is the one release a consumer has to edit a range for, and it cascades
  through every dependent, so it is kept for a break the consumer's build cannot see; a break the
  build names is a patch. Covers `@internal` exports, the order packages release in, and what a
  release's notes carry. Use when bumping a version, opening or reviewing a release PR, deciding
  whether a change breaks a consumer, or moving a peer range.
---

# Releases

Every package the workspaces publish is 0.x, and npm reads `^0.23.0` as `0.23.x`. A patch
reaches every consumer on its next `npm update`; a minor reaches nobody until somebody edits a
range. A minor also cascades: a dependent whose peer range names the old minor has to move it,
which is a minor of its own, and so on down to the CLI and every deployment.

**So a minor is kept for a break the consumer's build cannot see.** Everything else is a patch,
breaks included. Where a change has a part of each, it is a minor.

## A patch

A consumer takes it with `npm update` and either changes nothing, or its own build names what
to edit before anything runs:

- a fix, an addition, an internal change;
- a widened peer range, or a peer floor raised within the current minor;
- a renamed or removed export, type, subpath or parameter, or a new required field in a typed
  config: `tsc` or the bundler names it;
- anything tagged `@internal`, below.

**The build that has to name it includes a dependent's.** A dependent already on the
registry is compiled code, and a consumer's build never typechecks it again: there, only a
missing export is named, by the bundler. So a changed signature or meaning of anything a
released dependent calls is a minor, unless it ships under a new name with the old one
removed, which the bundler names as a missing export.

## A minor

The build cannot see the break, or the consumer answers it by moving a dependency rather than
by editing its own code:

- a value on the wire, such as a claim or header name in `g2a-protocol`. Both sides deploy
  together, and a mismatch is an outage rather than a build error;
- a plugin contract version, which fails when a Durable Object starts;
- what is already persisted: Durable Object storage, D1, a workflow's events and payloads, a
  recorded file format;
- the name or meaning of an env var, a secret or a binding, since nothing typechecks a
  deployment's configuration against the package;
- a behaviour change with no type change;
- a peer range moved onto a new minor, an upstream's or a sibling package's, and the Node floor.

## `@internal`

An export whose doc comment carries `@internal` exists for the workspaces' own repositories and
promises nobody else anything, so removing or renaming it is a patch. A changed signature or
meaning is not, by the rule above: a consumer still on the dependent's previous release runs
its compiled calls against the new code, and nothing names the mismatch. Change one under a
new name instead. The patch ships in one sitting with the patch of the repository that uses
it: upstream first, then the dependent, raising its peer floor to it.

Tag only what nothing outside those repositories imports. A deployment's import, or one in the
code `create-dynamicagents` scaffolds, makes an export public. Which exports a package tags is
the package's own, and its `AGENTS.md` says so.

`stripInternal` stays off in every `tsconfig.json`. With it on, `tsc` drops the tagged
declarations from the published types, and the repository that imports them stops compiling.

## A CLI

`create-dynamicagents` is run through `npm create`, which takes the latest, and nothing installs
it by range. So moving what it scaffolds onto is a patch there, and a minor is a break in its own
interface: a flag, or an answer it takes non-interactively.

## Releasing

A release is a pull request that bumps `version` with `npm version patch` or
`npm version minor`, never by hand, since a hand edit leaves `package-lock.json` behind. The bump
reaching `main` is what publishes it, through dev-agents' `.github/workflows/npm-release.yml`.
A release goes out when it is ready; nothing waits for another change to share its minor.

Upstream releases first, because a dependent whose range admits an unpublished version is one
nobody can install. Each dependent then raises its floor, and the CLI goes last. Each workspace's
`AGENTS.md` names its own order.

## Notes

Every version gets a GitHub release, a patch included, whose notes list the pull requests merged
since the previous version. A consumer crossing several versions reads each one's, and Dependabot
or Renovate gathers them for the range it moves. `npm-release.yml` is the home of how.

So **a pull request's title is the line a consumer reads**: say what changed for them, in their
terms. A patch that renames or removes something says so in its title, because that is where a
consumer whose build stopped compiling looks first.
