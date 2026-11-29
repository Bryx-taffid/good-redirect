# Contributing Guidelines

## Introduction

Thanks for your interest in contributing to Good Redirect!
Please take a moment to review this document before contributing.

This makes the contributing process more effective, and reduces a waste of time or energy.

There are many ways you can contribute, from improving documentation/README, submitting bug reports and feature requests
or writing code based on that which can be incorporated into the codebase.
Please, also use the issue tracker for support questions for now.

## Ground Rules

The goal is to maintain a diverse community that's pleasant for everyone.
Therefore, it is greatly appreciated to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Getting started

### How to open Pull Requests

**Please ask first before starting significant work!**

It is not a fun experience to invest a lot of time and energy, and then your PR may be declined. To avoid this, please
create an issue for feature requests, bug fixes, et cetera.

Ensure that all checks pass when submitting a pull request. For that, take a look
on [how to set up your development environment.](#how-to-set-up-your-development-environment)

If your PR is a work-in-progress and should not be reviewed yet,
create a draft PR. Otherwise, your PR will be reviewed after creation.

### How to file a bug report

**If you find a security vulnerability, do NOT open an issue. E-Mail 175310370+Bryx-taffid@users.noreply.github.com
instead.**
<!--TODO: Add PGP-encrypted E-Mail.-->

If you think you have found a bug in Good Redirect, make sure you have the latest version of Good Redirect - your issue
may already be fixed. If not, search our issues list and also check the closed issues.\
Maybe your issue is already discussed, then join the discussion there.
Maybe your issue is already fixed, but the bug fix is not already released.

Otherwise, create a new issue and make sure to answer the following questions:

1. What version of Good Redirect are you using?
2. What browser, operating system and processor architecture are you using?
3. What did you do?
4. What did you expect to see?
5. What did you see instead?

### How to request a feature, documentation improvement, ...

Maybe you want a new feature on Good Redirect, or improve the README, or asking how xy in Good Redirect works,...

At first, check if something similar is already discussed, by searching through the issues list (closed and open ones).

If you did not find such an issue, create a new one.
In case of feature requests, describe the feature you would like to see, why you need it, and how it should work.

### How to set up your development environment

Please check first that we approved your feature request or bug fix.
Also write into the related issue on what you work, to avoid that multiple people work on the exact same stuff.

#### Fork the repo

You need to fork the repo and clone it to your machine.
See the
[help page of Forgejo](https://forgejo.org/docs/latest/user/collaboration/pull-requests-and-git-flow/#create-a-pull-request)
for that.\
Please use a descriptive name for your branch in the following format: `<type>/name/<issue-number>`, where type is the
conventional-commit type.

#### Set up the environment

`Cd` into your `good-redirect` directory, and execute the following:

```console
pnpm install
```

#### Running the project

You need pnpm the newest `pnpm` version, and the newest Node 26 version. You also need a Chromium-based browser.

To run the project during development, execute the following:

```console
pnpm clean && pnpm build
```

Then, open your Chromium-based browser (or chrome), open the Extensions page, turn on developer settings,
and click on *Load unpacked*.

### Commit, Push, PR

#### Commits

Before committing, please fix styling and lint the code:

```console
pnpm lint:fix
pnpm format:fix
```

For commits, please adhere to the [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#summary)
(scopes are optional) and to
[The seven rules of a great Git commit message](https://cbea.ms/git-commit/#seven-rules).

Please use always one of the following commit types:

* build: Changes that affect the build system or external dependencies
* ci: Changes to our CI configuration files and scripts (e.g. GitHub Actions)
* docs: Documentation only changes
* feat: A new feature
* fix: A bug fix
* perf: A code change that improves performance
* refactor: A code change that neither fixes a bug nor adds a feature
* style: Changes that do not affect the meaning of the code (white-space, formatting, missing semicolons, et cetera)
* test: Adding missing tests or correcting existing tests

Example for a refactoring from another project, based on
[Bitcoin Core](https://github.com/bitcoin/bitcoin/commit/eb0b56b19017ab5c16c745e6da39c53126924ed6):

```
refactor: Simplify serialize.h's exception handling

Remove the 'state' and 'exceptmask' from serialize.h's stream implementations,
as well as related methods.

As exceptmask always included 'failbit', and setstate was always called with
bits = failbit, all it did was immediately raise an exception. Get rid of
those variables, and replace the setstate with direct exception throwing
(which also removes some dead code).

As a result, good() is never reached after a failure (there are only 2
calls, one of which is in tests), and can just be replaced by !eof().

fail(), clear(n) and exceptions() are just never called. Delete them.
```

#### Push and PR

Then, push the branch. Edit stuff again if needed, commit, push,......

At the end, open a PR against the main branch of
the [good-redirect repo](https://github.com/Bryx-taffid/good-redirect).
The PR will be reviewed then.

## Attribution

This Contributing Guideline is based on the following resources:

Content based on [github.com/github/opensource.guide](https://github.com/github/opensource.guide) used under
the [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) license.

Shoutout to [@nayafia](https://github.com/nayafia) for her great
[contributing template](https://github.com/nayafia/contributing-template).

And shoutout to the
[Contributing Guidelines of Active Admin](https://github.com/activeadmin/activeadmin/blob/HEAD/CONTRIBUTING.md),
they also heavily inspired me.

Some portions of
[celery's Contributing Guideline](https://github.com/celery/celery/blob/main/CONTRIBUTING.rst), [Elasticsearch's Contributing Guideline](https://github.com/elastic/elasticsearch/blob/master/CONTRIBUTING.md)
were used.

The commit types are based on
the [Angular Commit Message Guidelines](https://gist.github.com/pmutua/7008c22908f89eb8bd21b36e4f92b04f#type)