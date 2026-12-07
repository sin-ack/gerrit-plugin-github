# Gerrit GitHub Plugin

[![Build](https://github.com/sin-ack/gerrit-plugin-github/actions/workflows/build.yml/badge.svg)](https://github.com/sin-ack/gerrit-plugin-github/actions/workflows/build.yml)
![Gerrit 3.14 / 3.15](https://img.shields.io/badge/Gerrit-3.14%20%7C%203.15-blue)
![Bazel Bzlmod](https://img.shields.io/badge/Build-Bazel%20(Bzlmod)-43a047)
![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-lightgrey)

Bridge **GitHub** and **Gerrit Code Review** seamlessly — keep Gerrit as the source of truth for structured code review while letting contributors open pull requests, discuss changes, and run GitHub Actions directly from GitHub.

> [!IMPORTANT]
>
> This plugin is a fork of the [original Gerrit GitHub plugin](https://gerrit.googlesource.com/plugins/github) (Apache-2.0, now deprecated), modernized for current Gerrit releases (3.14 & 3.15) with a GitHub App–based architecture and deep bidirectional sync.
>
> **This plugin is maintained for personal use, on a best-effort basis, with no guarantees of correctness or support. New features are currently not accepted.**
>
> For an officially-supported alternative, see the [GerritForge GitHub plugin](https://github.com/GerritForge/github).

---

## Table of Contents

- [Why Use Gerrit and GitHub Together?](#why-use-gerrit-and-github-together)
- [Features](#features)
  - [Two-App Security Model & Authentication](#two-app-security-model--authentication)
  - [Repository Import & Replication](#repository-import--replication)
  - [Pull Request ↔ Gerrit Change Sync](#pull-request--gerrit-change-sync)
  - [Bidirectional Comments, Reviews & Votes](#bidirectional-comments-reviews--votes)
  - [GitHub Actions CI Integration](#github-actions-ci-integration)
  - [GitHub Organization & Team Groups](#github-organization--team-groups)
  - [OpenGraph Link Preview Integration](#opengraph-link-preview-integration)
- [Installation & Setup](#installation--setup)
  - [1. Install Prerequisites & Plugin Artifacts](#1-install-prerequisites--plugin-artifacts)
  - [2. Register the Two GitHub Apps](#2-register-the-two-github-apps)
  - [3. Run `gerrit init`](#3-run-gerrit-init)
  - [4. Additional Configuration](#4-additional-configuration)
- [Building from Source](#building-from-source)
  - [Standalone Build (Bzlmod)](#standalone-build-bzlmod)
  - [In-Tree Gerrit Build](#in-tree-gerrit-build)
  - [Building `singleusergroup`](#building-singleusergroup)

---

## Why Use Gerrit and GitHub Together?

Many people see Gerrit and GitHub as opposites: the pull-request model adopted
by GitHub is often used as a "shortcut" compared to the more comprehensive and
structured code-review process in Gerrit. Gerrit provides a more correct model
of change and review management, based on interdiffs:
https://gist.github.com/thoughtpolice/9c45287550a56b2047c6311fbadebed2

There are many discussion threads on the topic of using both together:
- http://programmers.stackexchange.com/questions/173262/gerrit-code-review-or-githubs-fork-and-pull-model
- http://stackoverflow.com/questions/2451644/gerrit-with-github
- http://julien.danjou.info/blog/2013/rant-about-github-pull-request-workflow-implementation

Having GitHub as a way to contribute and use a project is however still useful:

- **Reach & discoverability** — GitHub is where most open-source contributors
  already live, making projects easy to discover and follow.
- **Offloaded read traffic** — Hosting a public replica on GitHub absorbs
  everyday `git clone` and `git fetch` traffic.
- **Low barrier to entry** — First-time and drive-by contributors can open pull
  requests using the GitHub workflow they already know, without having to learn
  Gerrit up front.
- **Structured code review & governance** — Gerrit remains the source of truth,
  providing fine-grained ACLs, patch-set-based review, relation chains, and
  strict submit requirements.

So those preferring the better code-review UX of Gerrit can still keep their
project approachable by using this plugin's integration.

---

## Features

### Two-App Security Model & Authentication

Instead of requesting broad user OAuth scopes, the plugin separates **acting on GitHub** from **user sign-in** across two GitHub Apps:

- **Gerrit App** — Authenticates via installation tokens to import repositories, replicate branches/tags, sync pull requests and comments, resolve org/team groups, and trigger/vote on CI.
- **Sign-in App** — Requests only **read-only email addresses**, so signing in to Gerrit never authorizes Gerrit to act on a user's behalf on GitHub.
- **SSH Key Import** — Automatically imports a user's public GitHub SSH keys into Gerrit during onboarding.
- **Encrypted Token Storage** — Persisted OAuth tokens are encrypted at rest with rotatable cipher keys (`github-key.<id>`).

### Repository Import & Replication

- **Self-Service Import** — Users with the `Create Project` capability can import any repository where the GitHub App is installed via **GitHub → Repositories**.
- **Clean Replication** — Replicates only branches and tags as the GitHub App (ignoring Gerrit magic refs).
- **Quota Enforcement** — Verifies repository size and namespace limits against Gerrit quota plugins (such as the [quota plugin](https://gerrit.googlesource.com/plugins/quota/+/refs/heads/master/src/main/resources/Documentation/config.md#quota)) before importing, so users cannot bypass quotas by importing large GitHub repos.

### Pull Request ↔ Gerrit Change Sync

Pull requests are imported automatically via webhooks under the `github-app` service user (configurable via `github.appAccount`):

- **Squashed Changes** — Each PR is squashed into a single Gerrit change on its target branch, preserving individual commit messages and crediting authors. A deterministic `Change-Id` derived from the PR ensures subsequent pushes don't create duplicates.
- **Stacked PRs** — Pull requests stacked on top of one another (e.g. with `gh stack`) are imported as a Gerrit relation chain on the base PR's target branch, so the stack can be reviewed just as it would be on GitHub.
- **Full Lifecycle Sync**:
  - Posts a comment on newly imported PRs linking to their Gerrit change.
  - Draft PRs ↔ Gerrit Work-in-Progress (WIP) changes.
  - Closing / reopening PRs ↔ abandoning / restoring changes.
  - Editing PR titles or descriptions updates the Gerrit change's commit message.
  - Merging in Gerrit closes the PR with a comment linking to the merged commit.

### Bidirectional Comments, Reviews & Votes

| Direction | What Gets Synced |
| :--- | :--- |
| **GitHub → Gerrit** | Issue comments, PR reviews, inline review comments, approvals / change requests, thread (un)resolutions, comment edits, and comment deletions. |
| **Gerrit → GitHub** | Change comments, inline comments, commit-message comments (included in the main reply), `Code-Review` votes (posted as PR reviews), and thread (un)resolutions. |

Notable details:
- **Permission-Aware Votes** — GitHub approvals and change requests become Gerrit `Code-Review` votes scaled to the highest magnitude the reviewer is permitted to cast in Gerrit (e.g. `+1` for regular users, `+2` for project owners).
- **Out-of-Diff Comments** — Inline comments left on individual GitHub commits or lines outside the current squashed diff are preserved as file-level comments with the relevant diff attached.
- **HTML → Markdown Conversion** — HTML in imported comments (such as reviews from code review agents) is converted to Gerrit-native Markdown with HTML comments stripped.
- **Long Comment Truncation** — Comments exceeding Gerrit's `change.commentSizeLimit` are cleanly truncated at line boundaries with a pointer to GitHub instead of failing import.
- **Edits & Deletions** — Editing or deleting a comment on GitHub replaces its text in Gerrit in place—marked *(edited on GitHub)* or *(deleted on GitHub)*—while keeping votes and replies intact. (Edits and deletions on Gerrit are not synced back.)
- **Thread Resolution** — Synced in both directions, inserting synthetic comments on Gerrit when a GitHub review thread is resolved or unresolved without text.
- **Virtual Accounts** — Comments from GitHub users without a Gerrit account create a placeholder account; if that user later signs in to Gerrit, they adopt their comments automatically.  On the GitHub side, comments are always posted as the GitHub App.

### GitHub Actions CI Integration

Run GitHub Actions workflows on Gerrit changes and automatically vote check results back to Gerrit:

- **Branch Push & Cleanup** — Pushes patch sets to `review/<change>/<patchset>` branches in a configured CI repository (`plugin.github-plugin.ciRepository`), and cleans up branches once a result is posted, a newer patch set is uploaded, or the change is merged/abandoned.
- **Automatic Voting** — Listens for `check_run` webhooks for the configured `ciCheck` and votes on `ciLabel` (`Verified` by default: `+1` on success, `-1` on failure/timeout).
- **Layered Trust Model**:
  - Patch sets from members of `ciTrustedGroup` are pushed automatically.
  - External contributor patch sets are pushed once a trusted member votes `ciTriggerLabel` (default `Code-Review+1`).
  - **Protected Paths** (`.github` by default) are held back unless both uploader and owner are trusted, or a maintainer audits the changes and votes on an optional `ciProtectedLabel` (e.g. `CI-Review`). If no protected label is configured, the App asks maintainers to review and vote manually instead.
  - `refs/meta/config`, private, and WIP changes are skipped until public and ready for review.

See [`Documentation/ci.md`](github-plugin/src/main/resources/Documentation/ci.md) for full `project.config` settings and `CI-Review` submit-requirement examples.

### GitHub Organization & Team Groups

Provides `github/<organization>` and `github/<organization>/<team>` groups for use in Gerrit ACLs. Membership is queried as the GitHub App for organizations where it is installed (requires the `Members: Read-only` organization permission) and applies to users who signed in with GitHub.

### OpenGraph Link Preview Integration

When the [Sunbird Gerrit OpenGraph plugin](https://github.com/sunbird-tools/gerrit-plugins) is loaded alongside this plugin, it automatically registers a `PreviewContributor` that adds a **"Visit GitHub PR"** link to rich link previews for any change imported from a pull request. No extra configuration is required.

---

## Installation & Setup

### 1. Install Prerequisites & Plugin Artifacts

1. Ensure the core **`replication`** and **`singleusergroup`** plugins are installed in `$GERRIT_SITE/plugins/`.
   *(Since Gerrit 3.3, `singleusergroup` is a core plugin included in the Gerrit tree; it is required so Gerrit can use individual users in ACLs.)*
2. Copy the built artifacts from this plugin:
   - `github-oauth.jar` → `$GERRIT_SITE/lib/`
   - `github-plugin.jar` → `$GERRIT_SITE/plugins/`

### 2. Register the Two GitHub Apps

Register both Apps at `https://github.com/settings/apps/new` (or under your GitHub organization's settings). Replace `https://review.example.org` with your Gerrit canonical URL.

#### App 1: Gerrit App (acts on GitHub)

| Setting | Value |
| :--- | :--- |
| **GitHub App name** | `Gerrit` (or your instance name) |
| **Homepage URL** | `https://review.example.org` |
| **Webhook URL** | `https://review.example.org/plugins/github-plugin/webhook` |
| **Webhook secret** | A strong random secret |
| **Repository permissions** | `Contents` (**Read and write**), `Pull requests` (**Read and write**), `Workflows` (**Read and write**), `Issues` (**Read-only**), `Checks` (**Read-only**, *if using GitHub Actions CI*) |
| **Organization permissions** | `Members` (**Read-only**) |
| **Subscribe to events** | `Pull request`, `Issue comment`, `Pull request review`, `Pull request review comment`, `Pull request review thread`, and `Check run` (*if using GitHub Actions CI*) |

Generate a **private key** for the App, save it to `$GERRIT_SITE/data/github-plugin/app.pem` (readable only by the Gerrit user), and install the App on the repositories/organizations you want to integrate.

#### App 2: Sign-in App (user authentication)

| Setting | Value |
| :--- | :--- |
| **GitHub App name** | `Gerrit sign-in` |
| **Homepage URL** | `https://review.example.org` |
| **Callback URL** | `https://review.example.org/oauth` |
| **Expire user authorization tokens** | Checked |
| **Webhook** | Inactive |
| **Account permissions** | `Email addresses` (**Read-only**) — *no other permissions* |

Generate a **client secret** for the App. This App does not need to be installed on any repositories.

### 3. Run `gerrit init`

Run Gerrit's interactive initializer to configure authentication, both GitHub Apps, the token encryption key, and replication auto-reload:

```bash
java -jar gerrit.war init -d "$GERRIT_SITE"
```

Key prompts to configure:

- **User Authentication**:
  - Authentication method: `HTTP`
  - Get username from custom HTTP header: `Y`
  - Username HTTP header: `GITHUB_USER`
  - SSO logout URL: `/oauth/reset`
- **GitHub Integration**:
  - GitHub URL: `https://github.com` (or your GitHub Enterprise URL)
  - GitHub API URL: `https://api.github.com`
  - GitHub App ID: `<App ID of the Gerrit App>`
  - GitHub App Webhook Secret: `<webhook secret of the Gerrit App>`
  - GitHub App private key file: `data/github-plugin/app.pem`
  - Sign-in GitHub App Client ID: `<Client ID of the Sign-in App>`
  - Sign-in GitHub App Client Secret: `<client secret of the Sign-in App>`
  - Gerrit account of the GitHub App: `github-app`
  - Gerrit OAuth implementation: `http` (or `oauth`)

`gerrit init` also generates a 16-byte encryption key (readable only by its owner) for OAuth tokens and enables `gerrit.autoReload` in `etc/replication.config`.

### 4. Additional Configuration

- **Server & OAuth settings** (HTTP proxy via `http.proxy`, timeouts, `github-key` cipher rotation, wizard flows, `appAccount`): see [`Documentation/config.md`](github-plugin/src/main/resources/Documentation/config.md).
- **GitHub Actions CI** (`ciRepository`, `ciCheck`, `ciTrustedGroup`, `ciProtectedPaths`, `ciProtectedLabel`): see [`Documentation/ci.md`](github-plugin/src/main/resources/Documentation/ci.md).

---

## Building from Source

This plugin is built with [Bazel](https://bazel.build/), preferably via [Bazelisk](https://github.com/bazelbuild/bazelisk). Both the [Bazel module (Bzlmod) standalone build](https://ostrovsky.org/gerrit/bzlmod/bzlmod_presentation.html#/) and the legacy in-tree Gerrit build are supported.

### Standalone Build (Bzlmod)

Supported with **Gerrit 3.14 and 3.15**.

```bash
git clone https://github.com/sin-ack/gerrit-plugin-github
cd gerrit-plugin-github
bazelisk build //:github
```

Build outputs:
- `bazel-bin/github.zip` (archive containing both JARs)
- `bazel-bin/github-oauth.jar`
- `bazel-bin/github-plugin.jar`

#### Testing & Formatting

```bash
# Run all tests
bazelisk test //...

# Format Java and Bazel files
bazelisk run //:format
bazelisk run //:format.check
```

#### Targeting a Different Gerrit Release

Standalone builds compile and test against `GERRIT_API_VERSION` in `MODULE.bazel`. To build against another Gerrit version (e.g. `3.14.6`):

```bash
sed -i 's/^GERRIT_API_VERSION = .*/GERRIT_API_VERSION = "3.14.6"/' MODULE.bazel
bazelisk test --lockfile_mode=update //...
```

### In-Tree Gerrit Build

Supported with **Gerrit 3.15**. Clone or symlink the plugin into Gerrit's `plugins/` directory and link `external_plugin_deps.MODULE.bazel` in place of Gerrit's placeholder file.

> [!TIP]
> If linking a checkout that was previously built standalone, remove its `bazel-*` convenience symlinks first so Bazel does not try to load packages through them.

```bash
git clone --recurse-submodules https://gerrit.googlesource.com/gerrit
git clone https://github.com/sin-ack/gerrit-plugin-github
cd gerrit/plugins
ln -s ../../gerrit-plugin-github github
rm external_plugin_deps.MODULE.bazel
ln -s github/external_plugin_deps.MODULE.bazel .
cd ..

# Build and test
bazelisk build --lockfile_mode=update plugins/github
bazelisk test --lockfile_mode=update plugins/github/...

# Lint the plugin UI against Gerrit's ESLint config
bazelisk test --lockfile_mode=update plugins/github/github-plugin/web:lint_test
```

Artifacts are written to `bazel-bin/plugins/github`.

### Building `singleusergroup`

If you need to build the core `singleusergroup` plugin from a recursive Gerrit clone:

```bash
cd gerrit
bazelisk build plugins/singleusergroup
cp bazel-bin/plugins/singleusergroup/singleusergroup.jar "$GERRIT_SITE/plugins/"
```
