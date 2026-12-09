---
name: releases
description: >-
  Whether a change to a published dynamicagents package is a patch or a minor, and how a release
  goes out. On 0.x a minor is the one release a consumer has to edit a range for, and it cascades
  through every dependent, so it is kept for a break the consumer's build cannot see; a break the
  build names is a patch. Covers widening a peer range for an upstream's minor, the order packages
  release in, and what a release's notes carry. Use when bumping a version, opening or reviewing a
  release PR, deciding whether a change breaks a consumer, or widening or moving a peer range.
---

# Releases

Every package the workspaces publish is 0.x, and npm reads `^0.23.0` as `0.23.x`. A patch
reaches every consumer on its next `npm update`; a minor reaches nobody until somebody edits a
range. A minor also cascades: a dependent whose peer range stops before it has to change that
range, and how it does decides whether the cascade goes on. That is "An upstream's minor" below.

**So a minor is kept for a break the consumer's build cannot see.** Everything else is a patch,
breaks included. Where a change has a part of each, it is a minor.

## A patch

A consumer takes it with `npm update` and either changes nothing, or its own build names what
to edit before anything runs:

- a fix, an addition, an internal change;
- a peer range widened to admit an upstream's new minor, or a peer floor raised within a minor
  the range already admits;
- a renamed or removed export, type, subpath or parameter, or a new required field in a typed
  config: `tsc` or the bundler names it.

**The build that has to name it includes a dependent's.** A dependent already on the
registry is compiled code, and a consumer's build never typechecks it again: there, only a
missing export is named, by the bundler. So a changed signature or meaning of anything a
released dependent calls is a minor, unless it ships under a new name with the old one
removed, which the bundler names as a missing export.

So a patch that renames or removes an export a dependent imports ships in one sitting with
the dependent's patch that follows it, raising its floor to it: until that is out, the
dependent's latest release does not bundle.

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
- a peer range that stops admitting a minor it admitted, an upstream's or a sibling package's,
  which is a floor raised onto a newer minor; and the Node floor.

## An upstream's minor

When an upstream releases a minor, a dependent whose range stops before it **widens** the range
to admit it, `>=0.23.0 <0.25.0` rather than `>=0.24.0 <0.25.0`, in a patch, whenever it runs on
the new minor with no change of its own. Its devDependency moves to the new minor, which is what
its build and specs then run against. A consumer still on the old minor keeps taking the
dependent's patches, and one that moves takes the same release.

It **raises the floor** instead, in a minor, when it does need a change: a fix for what the
upstream broke, or something only the new minor has. A later change that starts using
something newer than the floor raises the floor to it: a patch within the minor the floor is
in, and a minor onto a newer one.

Nothing checks the floor. The build and the specs run only against the installed copy, the
newest the range admits, so the floor is a claim about the oldest version it names, and
whoever imports something new answers for it. `devkit-verify-peer-ranges` holds the range to
the installed copy and no further. The ceiling stays just past the newest minor the specs ran
against, never open: a minor nobody has run is a claim nobody made.

The same goes for a peer outside the train: a new minor of `agents` or Think that core runs on
unchanged is a widened range and a core patch.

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
nobody can install. Each dependent then widens its range or raises its floor, as above, and the
CLI goes last. Each workspace's
`AGENTS.md` names its own order.

## Notes

Every version gets a GitHub release, a patch included, whose notes list the pull requests merged
since the previous version. A consumer crossing several versions reads each one's, and Dependabot
or Renovate gathers them for the range it moves. `npm-release.yml` is the home of how.

So **a pull request's title is the line a consumer reads**: say what changed for them, in their
terms. A patch that renames or removes something says so in its title, because that is where a
consumer whose build stopped compiling looks first.
