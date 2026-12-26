# Contributing Guide

xmlsax-typescript is part of the [Eclipse AAS Core Works](https://projects.eclipse.org/projects/dt.aascw) project.

## Eclipse Contributor Agreement

Before your contribution can be accepted, you must electronically sign the
[Eclipse Contributor Agreement (ECA)](https://www.eclipse.org/legal/ECA.php).
To do so, create an [Eclipse Foundation account](https://accounts.eclipse.org/user/register)
with the same email address you use for your git commits, and sign the ECA from your account page.
The `eclipsefdn/eca` check on each pull request verifies this.

## Security Issues

Do not report vulnerabilities through public issues; see [SECURITY.md](SECURITY.md).

## Issues

Please report bugs and feature requests through GitHub issues:
[https://github.com/eclipse-aascw/xmlsax-typescript/issues](https://github.com/eclipse-aascw/xmlsax-typescript/issues)

## Before You Code

1. Open an issue to discuss larger changes before implementation.
2. If you work on a branch, prefer descriptive branch names.
3. Keep pull requests focused and small enough for review.

## Local Setup

CI runs tests on Node.js 22 and 24. Use Node.js 22.12.0 or later for fast-check.
The published package still supports Node.js 20+.

1. Install dependencies:
   npm ci
2. Run all quality checks:
   npm run verify

## Required Checks Before Pull Request

Run all of the following locally:

1. npm run lint
2. npm run test
3. npm run test:integration
4. npm run test:fuzz
5. npm run build

## Commit Messages

Use concise, imperative commit messages and explain why in the body for non-trivial changes.

## Pull Requests

1. Reference related issues in the pull request description.
2. Include a short change summary and any breaking-change notes.
3. Add or update tests whenever behavior changes.

## Releases

1. Create GitHub releases with v-prefixed semantic version tags only, for example v1.2.3 or v1.2.3-rc.1.
2. The publish workflow derives the package version from the release tag and updates package.json and package-lock.json automatically before publishing to npm.
3. The workflow stages the package on npm with `npm stage publish`; it does not go live on its own.
4. A maintainer with publish access approves the staged version with 2FA, either on npmjs.com under Staged Packages or with `npm stage approve <stage-id>` (find the ID with `npm stage list xmlsax-typescript`). Use `npm stage reject <stage-id>` to discard it.
5. After staging, the workflow commits version updates for package.json and package-lock.json back to main.
