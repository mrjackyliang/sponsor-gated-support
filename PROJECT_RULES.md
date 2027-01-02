# PROJECT_RULES.md

<!--
PROJECT_RULES.md records the repository's current, enforceable operating contract. Describe what
exists and how contributors work with it today. Product aspirations, future capabilities, and
unresolved product decisions belong in VISION.md.

Keep the top-level sections below in this order. If an enforceable repository rule does not fit a
canonical section, add a descriptive third-level heading under "Additional Project Rules" rather
than creating another second-level section. Do not hard-code tool, dependency, platform, or
release versions; point to the authoritative manifest or configuration instead.

Follow the "Vision and Project Rules" section of conventions/nova.md: describe the present only,
write no counts, do not restate rules owned by CLAUDE.md, AGENTS.md, or conventions/*.md, and
keep this guide comment under any section that has no content yet instead of writing filler.
-->

## Project Identity

### Name and Description

- **Project name:** Sponsor Gated Support (`sponsor-gated-support`)
- **Description:** A GitHub Action that saves issue support for your sponsors and recognized contributors.
- **Primary languages:** TypeScript
- **Frameworks / runtimes:** GitHub Actions on the runtime declared in `action.yml` (bundled with `@vercel/ncc`); Docusaurus via `@cbnventures/docusaurus-preset-nova` for the documentation site

### Repository URL

- **URL:** https://github.com/mrjackyliang/sponsor-gated-support

## Repository Structure

### Repository Layout

```text
sponsor-gated-support/
├── .changelog/                     — Pending changelog fragments for `nova utility changelog`
├── .github/                        — Nova-generated issue templates, funding links, and workflows
├── apps/
│   └── docs/                       — Docusaurus documentation workspace
├── assets/                         — Project-owned supporting assets for Nova integrations
├── conventions/                    — Nova-generated coding conventions
├── packages/
│   └── sponsor-gated-support/      — The GitHub Action package (source, tests, bundle output)
├── scripts/                        — Root maintenance scripts (Nova linking)
├── tests/                          — Root project-contract tests
├── action.yml                      — GitHub Action metadata: inputs, output, runtime, branding
├── nova.config.json                — Nova project, workspace, workflow, and environment configuration
├── package.json                    — Root workspace manifest and orchestration scripts
└── SPONSOR_EXEMPT                  — This repository's own exempt list, read by its sponsor-check workflow
```

`build/` folders (the package's ncc bundle, the docs site output, and the root assembled artifacts) are build output and are gitignored.

### Source Structure

- `packages/sponsor-gated-support/src/` — Action entry point and orchestrator at the root of `src/`.
  - `lib/` — Event handlers, the GitHub adapter, Zod schemas, and input/exempt-file utilities.
  - `types/` — Type declarations mirroring `src/` (`lib/` aliases plus `run`, `index`, and `shared` declarations).
  - `tests/` — Vitest suites mirroring `src/` (Vitest includes only `src/tests/**/*.test.ts`).
- `apps/docs/` — Documentation workspace.
  - `docs/` — Documentation pages (`getting-started/`, `reference/`, and the overview).
  - `blog/` — Release and announcement posts plus `authors.yml`.
  - `src/` — Homepage (`pages/`), its type declarations (`types/`), and docs content tests (`tests/`).
  - `static/` — Favicons, logos, web manifest, and thumbnails.
- `tests/` — Root Vitest suites that verify the repository root contract.

### Key Files

| File                                                   | Purpose                                                                                                                                                     | When to modify                                                                                                   |
|--------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| `action.yml`                                           | Action metadata: inputs, defaults, output, runtime; `runs.main` points at the package bundle and is rewritten to `action/index.js` on the `releases` branch | Adding or changing inputs (name, description, and author are synced by the `github-action sync-identity` recipe) |
| `packages/sponsor-gated-support/src/run.ts`            | Orchestrator and event dispatch                                                                                                                             | Supporting new event types                                                                                       |
| `packages/sponsor-gated-support/src/lib/action.ts`     | Gating and moderation logic                                                                                                                                 | Changing issue or comment behavior                                                                               |
| `packages/sponsor-gated-support/src/lib/github.ts`     | GitHub adapter (`Runner`): GraphQL, sponsors, webhook parsing                                                                                               | Adding GitHub operations or following an upstream API change                                                     |
| `packages/sponsor-gated-support/src/lib/utility.ts`    | `getConfig` (action inputs) and `getSponsorsExempt` (exempt-file reader)                                                                                    | Changing how inputs or the exempt file are read                                                                  |
| `packages/sponsor-gated-support/src/lib/schema.ts`     | Zod schemas: input configuration and defaults, plus the GitHub payload and sponsorship shapes                                                               | Changing input shape, defaults, or payload fields                                                                |
| `packages/sponsor-gated-support/src/types/shared.d.ts` | Project-owned event, sponsor, author-role, and adapter types shared across modules                                                                          | Changing the adapter contract or project-owned events                                                            |
| `apps/docs/docs/reference/inputs.mdx`                  | Documented action inputs                                                                                                                                    | Whenever inputs are added, renamed, or change defaults                                                           |
| `apps/docs/docusaurus.config.ts`                       | Documentation site configuration                                                                                                                            | Changing docs metadata, navigation, or deployment                                                                |
| `nova.config.json`                                     | Nova configuration, including the `INPUT_*` local variables and the publish workflow's `github-action` deploy settings                                      | Adding inputs, changing workflows, or changing release branch settings                                           |

## Build and Tooling

### Prerequisites

| Tool           | Version source                       | Purpose                                            |
|----------------|--------------------------------------|----------------------------------------------------|
| Node.js        | Root `package.json` `engines`        | Local development, builds, and local action runs   |
| npm            | Root `package.json` `packageManager` | Workspace-aware package manager                    |
| Action runtime | Root `action.yml` `runs.using`       | Runtime used by consuming GitHub Actions workflows |

### Commands

All commands run from the repository root.

| Command             | What it does                                                                                                                    |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------|
| `npm install`       | Install every workspace; the package `postinstall` builds the action bundle                                                     |
| `npm run dev`       | Run the action locally through `@github/local-action` with `packages/sponsor-gated-support/.env`, and start the docs dev server |
| `npm run prod`      | Check and build the docs workspace, then serve the built docs site (the action package has no `prod` script)                    |
| `npm run check`     | Run root lint, type checks, and Vitest, then the `check` script of each workspace                                               |
| `npm run build`     | Build the action bundle and the docs site, then assemble the `documentation` artifact into the root `build/`                    |
| `npm run deploy`    | Runs nothing: no workspace defines a `deploy` script. Releases ship only through `nova-publish-project.yml`                     |
| `npm run clean`     | Clean the docs workspace and the assembled root `build/` (the action package has no `clean` script)                             |
| `npm run changelog` | Record, preview, or cut releases through Nova                                                                                   |
| `npm run recipes`   | Apply the recipes enabled in `nova.config.json`                                                                                 |

### Environment Variables

In production every setting arrives as an action input through the workflow `with:` block, not as an environment variable.

| Variable                                                                                 | Required                                          | Sensitive                                                                      | Purpose                                                                                                                                                          |
|------------------------------------------------------------------------------------------|---------------------------------------------------|--------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `GITHUB_REPOSITORY_OWNER`                                                                | Organization mode only                            | No                                                                             | Set by the Actions runner; the adapter throws when `IS_ORGANIZATION` is true and it is missing                                                                   |
| `INPUT_*` (in `packages/sponsor-gated-support/.env`)                                     | No                                                | Yes for `INPUT_GITHUB_PERSONAL_ACCESS_TOKEN` and `INPUT_GITHUB_WORKFLOW_TOKEN` | Action inputs for local runs through `@github/local-action`; declared under the package workspace in `nova.config.json`                                          |
| `ACTIONS_RUNNER_DEBUG` / `ACTIONS_STEP_DEBUG` (in `packages/sponsor-gated-support/.env`) | No                                                | No                                                                             | Debug output toggles for local runs                                                                                                                              |
| `NODE_ENV`, `LOG_LEVEL`, `LOG_TIME` (in the root `.env`)                                 | No                                                | No                                                                             | Nova CLI environment and log settings                                                                                                                            |
| `SGS_*` repository variables and the `SGS_PERSONAL_ACCESS_TOKEN` secret                  | Yes, for this repository's sponsor-check workflow | Yes for `SGS_PERSONAL_ACCESS_TOKEN`                                            | Inputs for this repository's own `nova-check-sponsor-gated-issues-sponsor-check.yml`; the `SGS_` prefix comes from `environment.workflows` in `nova.config.json` |

## Workspace Rules

### Workspace Inventory

| Workspace                          | Package name                    | Role    | Policy    | Responsibility                                          |
|------------------------------------|---------------------------------|---------|-----------|---------------------------------------------------------|
| `./`                               | `sponsor-gated-support-project` | project | freezable | Root orchestration, root tests, and project-level files |
| `./apps/docs`                      | `sponsor-gated-support-docs`    | docs    | freezable | Documentation site published to GitHub Pages            |
| `./packages/sponsor-gated-support` | `sponsor-gated-support`         | package | trackable | The GitHub Action source and ncc bundle                 |

### Versioning and Release Model

- `nova.config.json` sets `versionStrategy: semver` and `lockStepVersioning: true`. The trackable action package carries the released version; the freezable root and docs workspaces stay at `0.0.0`.
- Changelog workspace order comes from `settings.changelog.workspaceOrder` in `nova.config.json`. The package's `CHANGELOG.md` is generated from `.changelog/` fragments.
- Release tags are `v`-prefixed SemVer. Consumers pin either an exact tag or the floating major tag (for example `@v2`) that the publish workflow moves on each stable release.

### Manifest and Configuration Rules

- Dependency pinning, manifest cleanup, and identity fields are enforced by the `package-json` recipes configured per workspace in `nova.config.json`.
- Action inputs must stay in step across `action.yml`, the `INPUT_*` variables in `nova.config.json`, the `configuration` schema in `src/lib/schema.ts`, `getConfig` in `src/lib/utility.ts`, and `apps/docs/docs/reference/inputs.mdx`.
- The publish workflow's `github-action` deploy settings (`ACTION_ENTRY_POINT`, `ACTION_OUTPUT_PATH`, `ACTION_YML_PATH`, `RELEASE_BRANCH_NAME`) live in the `publish` workflow entry of `nova.config.json`.

### Naming Conventions

| Entity                 | Convention                          | Example                                               |
|------------------------|-------------------------------------|-------------------------------------------------------|
| Action inputs          | SCREAMING_SNAKE_CASE                | `GITHUB_PERSONAL_ACCESS_TOKEN`, `ISSUE_LOCK_ON_CLOSE` |
| Parsed config keys     | camelCase                           | `githubPersonalAccessToken`, `issueLockOnClose`       |
| Webhook payload fields | snake_case (mirrors the GitHub API) | `node_id`, `author_association`                       |
| Local env vars         | `INPUT_` + action input name        | `INPUT_ISSUE_LABELS`                                  |

### Do / Don't

**Do:**
- Keep every GitHub call behind the adapter. Octokit, GraphQL, the workflow context, and webhook payload fields such as `author_association` or `node_id` belong only in `src/lib/github.ts` (exported as `Runner`, imported as `GithubAdapter`); core modules receive project-owned types from `src/types/shared.d.ts` and the adapter through its `Shared_GithubAdapter` shape, so tests pass a fake instead of mocking `@actions/github`.
- Build GraphQL operations as objects with `json-to-graphql-query`.
- Set the `result` output on every exit path of an event handler, including skips and failures.
- Guard early so runner resources aren't wasted: fail with `core.setFailed()` and `result: false` on unsupported actions and disabled settings, and skip with `core.info()` and `result: true` for `issue_comment` events on pull request conversations (before sponsor lookups) or when the issue lacks wanted labels (likewise for insider comments and already-locked issues).

**Don't:**
- Don't edit anything under a `build/` folder by hand; it is build output and is regenerated on the next build.

## Architecture and Data

### Architecture

Event-driven GitHub Action with a single entry point and one handler per webhook event. Dependencies point inward: `run.ts` wires configuration, the adapter, and handlers; `lib/action.ts` depends only on project-owned types and the adapter shape; only `lib/github.ts` touches GitHub.

```text
GitHub event (issues / issue_comment)
  │
  ▼
src/index.ts (entry point)
  │
  ▼
src/run.ts (orchestrator)
  - getConfig() ............... parse action inputs (Zod)
  - new GithubAdapter(config) . build the GitHub adapter
  - github.getContext() ....... read the workflow context
  - github.getSponsors() ...... fetch sponsors via GraphQL (paginated)
  - getSponsorsExempt() ....... read the exempt file
  │
  ▼  switch (context['eventName']) + github.parseIssuesEvent / parseIssueCommentEvent
src/lib/action.ts (event handlers, project-owned events only)
  - issuesAction() ........ gate issue opening; lock on close
  - issueCommentAction() .. moderate comments on gated issues
  │
  ▼
src/lib/github.ts (GitHub adapter: GraphQL mutations via Octokit)
  - addIssueComment / closeIssue / lockIssue / deleteIssueComment
```

### Data Flow and Ownership

1. **Input** — The Actions runner invokes the bundle with the event payload and inputs. `getConfig()` loads inputs; the adapter's `getContext()` reads the context. Both tokens are masked with `core.setSecret()`.
2. **Sponsor collection** — The adapter's `getSponsors()` queries `sponsorshipsAsMaintainer` 100 nodes per page (passing `SPONSOR_ACTIVE_ONLY` as `activeOnly`), follows `pageInfo` to the last page, and drops sponsors below `SPONSOR_MINIMUM`. `getSponsorsExempt()` reads exempt-file logins, and the orchestrator concatenates the two lists.
3. **Validation** — The adapter validates the event payload against `issuesPayload` or `issueCommentPayload` with `.safeParse()` and returns an `empty`, `invalid`, or `valid` result carrying a project-owned event (author login, author role, labels, node id, lock state).
4. **Decision** — The handler compares the issue labels against `ISSUE_LABELS`, then the user against sponsor logins and author role, and chooses welcome, close-and-lock, comment deletion, or skip.
5. **Output** — The adapter's GraphQL mutations perform the moderation; the `result` output is set and grouped logs (`Configuration`, `Context`, `Sponsors`, `Running`) are written.

The action keeps no state of its own; GitHub owns the issues, comments, and sponsorship data.

### Error Strategy

| Layer                | Strategy                                                                                                                                                                    |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Entry (`src/run.ts`) | try/catch around the whole run; `core.setFailed()` with the error message and `result: false` on any thrown error                                                           |
| Event handlers       | Invalid or empty payload, unsupported action, or disabled setting: `core.setFailed()` + `result: false` + return, without throwing                                          |
| Config load          | `configuration.parse()` throws on invalid inputs (for example a wrong token prefix); caught by the entry                                                                    |
| Sponsor fetch        | Throws a descriptive `Error` on an invalid GraphQL response or a missing organization owner; caught by the entry                                                            |
| Exempt file          | A missing or unreadable file logs `core.debug()` and returns an empty list                                                                                                  |
| GraphQL mutations    | When a non-sponsor opens a gated issue, a failed comment or close logs `core.warning()` and continues to the lock; every other mutation error bubbles up to the entry catch |

## Project Guardrails

### Security, Privacy, and Secrets

- Use the personal access token (`ghp_`) only to read sponsors, and the workflow token (`ghs_`) for every mutation, so moderation appears as the github-actions bot rather than the repository owner. The `configuration` schema enforces both prefixes.
- The personal access token needs only `read:org` and `read:user`; never ask for write scopes, because write access would make moderation appear as the owner instead of the bot.
- Sponsor queries include private sponsorships (`includePrivate: true`). The run logs only "Sponsors loaded", never the sponsor list.

### Platform and Domain Rules

<!-- Record rules imposed by the project's platforms or domain. Use fourth-level subsections here when different platforms need separate rules. -->

### Compatibility

- Consumers run the action on the runtime declared in `action.yml` `runs.using`; local development uses the Node.js range in the root `package.json` `engines`.
- The action handles only `issues` and `issue_comment` events; any other event fails with `result: false`.
- Inputs, their defaults, and the `result` output are a public contract for every consumer workflow pinned to a release tag.

## Testing and Verification

### Test Strategy

- **Action package** (`packages/sponsor-gated-support/src/tests/`) — Unit tests for the handlers, adapter, schemas, utilities, and orchestrator, using a fake adapter instead of mocking `@actions/github`. Coverage must meet `settings.coverage.minimum` in `nova.config.json`.
- **Docs workspace** (`apps/docs/src/tests/`) — Content tests for frontmatter, links, Markdown tables, terminology, and type declarations.
- **Root** (`tests/`) — Repository root contract and package script checks.

### Required Verification

<!-- List the checks required for documentation, implementation, packaging, and release changes. Reference commands defined under Build and Tooling. -->

## Documentation and Ownership

### Documentation Structure

- **Documentation site:** Docusaurus via `@cbnventures/docusaurus-preset-nova`, sourced from `apps/docs/` and published to GitHub Pages by `nova-publish-project.yml`. The site is English-only (`i18n.locales` in `apps/docs/docusaurus.config.ts`).
- **Pages:** `apps/docs/docs/getting-started/` (usage), `apps/docs/docs/reference/` (inputs, outputs, personal access token guide, terminology), and the overview page.
- **Blog:** `apps/docs/blog/` holds release and announcement posts.
- **READMEs:** the root and package `README.md` files are Nova-generated summaries; detailed setup lives on the documentation site.

### Ownership and Maintenance

- **Nova-generated (do not hand-edit; change `nova.config.json` or the generator, then regenerate):** `README.md` files, every `.env.sample`, `.gitignore`, `.github/` issue templates, `FUNDING.yml` and workflows, `conventions/`, `CLAUDE.md`, `AGENTS.md`, and the package `CHANGELOG.md` (built from `.changelog/` fragments by `nova utility changelog`).
- **Nova-created, then edited by hand:** `SPONSOR_EXEMPT`, created empty by the `check-sponsor-gated-issues` workflow generator when missing.
- **Partly synced:** `action.yml` is edited by hand, except name, description, and author, which the `github-action sync-identity` recipe keeps in step with `nova.config.json`.
- **Edited directly:** source, tests, docs content, `nova.config.json`, `VISION.md`, and `PROJECT_RULES.md`.
- When inputs change, update every location listed under Manifest and Configuration Rules.

## Publishing and Deployment

### Release Process

The action is not published to npm. It ships through `nova-publish-project.yml` when a GitHub Release is published:

- The workflow checks and builds the package and docs, copies `action.yml` and the package bundle (into `action/`) onto the `releases` branch, rewrites `runs.main` to `action/index.js`, and commits `Release <tag>`.
- It force-moves the release tag to that commit, and also moves the floating major tag unless the release is a prerelease or the tag is not `v`-prefixed SemVer.
- It refuses to publish a version whose `Release <tag>` commit is already on `releases`; delete that release before re-publishing.
- A manual run with `dry-run` turned off fails for the action target, because it needs a release tag.
- This repository's own sponsor-check workflow uses `mrjackyliang/sponsor-gated-support@v2`, so a stable `v2` release changes how this repository's issues are gated.

### CI/CD Workflows

| Workflow file                                                         | Trigger                                        | What it does                                                                                                    |
|-----------------------------------------------------------------------|------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| `.github/workflows/nova-check-sponsor-gated-issues-sponsor-check.yml` | `issues`, `issue_comment`                      | Runs the released action against this repository's issues and comments                                          |
| `.github/workflows/nova-lock-inactive-issues-lock-inactive.yml`       | Weekly schedule, manual (with dry run)         | Locks inactive issues and pull requests with `mrjackyliang/lock-inactive-threads`                               |
| `.github/workflows/nova-publish-project.yml`                          | Release published, manual (dry run by default) | Checks and builds, publishes the action to the `releases` branch and tags, and deploys the docs to GitHub Pages |

### Environments

| Environment                        | URL / Identifier                                               | Purpose                                                     |
|------------------------------------|----------------------------------------------------------------|-------------------------------------------------------------|
| `releases` branch and release tags | `uses: mrjackyliang/sponsor-gated-support@<tag>`               | The published action consumers run on their runners         |
| GitHub Releases                    | https://github.com/mrjackyliang/sponsor-gated-support/releases | Release notes; publishing one triggers the publish workflow |
| GitHub Pages                       | https://mrjackyliang.github.io/sponsor-gated-support/          | Documentation site                                          |

## Additional Project Rules

<!--
Place genuinely repository-specific enforceable rules here under descriptive third-level headings.
Do not create additional second-level sections. Prefer a canonical section above whenever one fits,
move future intentions to VISION.md, and leave historical context to git and the changelog.
-->
