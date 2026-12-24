# Security Policy

## Supported versions

The project is pre-release. There is no released version yet, so there is nothing to backport fixes to.
Once a `1.0.0` ships, this table gets filled in.

## Reporting a vulnerability

**Do not open a public issue.** Report it by email to <services@sovtech.pro>, with:

- a description of the issue and its impact
- steps to reproduce, or a proof of concept
- affected commit or version
- any suggested remediation

You should get an acknowledgement within 7 days. Please allow a reasonable window for a fix before disclosing
publicly. Reporters are credited in the release notes unless they ask not to be.

## Scope

In scope: the Bare worker speaking NFX-12 over HyperDHT, the Chromium renderer, the thin Pear shells,
the packaging/update-gate scripts under `shells/` and `packages/`, and CI workflow files.

Out of scope: the pinned `vendor/nutflix-pear` submodule (report those against
[`nutflix-pear`](https://github.com/SovereignTechnology/nutflix-pear)), the hosting infrastructure, and
issues that require an already-compromised machine or physical access.

## CI

On every push to `main` and every pull request, `.github/workflows/security.yml` runs gitleaks over current
files and commit history, CodeQL (javascript-typescript) and zizmor. For pull requests, the history scan
covers the PR's commits (`base.sha..head.sha`); pushes to `main` scan history reachable from `HEAD`. A
secret added and removed before the PR base is absent from both PR scans.

`ci.yml` has typecheck, build, tests, lockfile and registry-signature checks, and packaging on every platform.
