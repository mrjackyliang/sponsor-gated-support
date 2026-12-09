# VISION.md

<!--
VISION.md records the durable product intent behind the repository. Describe why the project
exists, what it should become, and the boundaries that should continue to guide it. Current
repository mechanics, commands, and implementation rules belong in PROJECT_RULES.md.

Keep the top-level sections below in this order. If important vision material does not fit any
canonical section, add a descriptive third-level heading under "Additional Vision Notes" rather
than creating another second-level section. Do not hard-code tool, dependency, platform, or
release versions; point to their authoritative manifests or configuration when relevant.

Follow the "Vision and Project Rules" section of conventions/nova.md: write no counts, leave
history and shipped roadmap items to git and the changelog, and keep this guide comment under any
section that has no content yet instead of writing filler.
-->

## Purpose

### Origin

<!-- What experience, unmet need, or recurring frustration led to this project? -->

### Problem Statement

GitHub issues are open to everyone, so project owners end up providing free, time-consuming support to users who have never sponsored or contributed to the project. GitHub has no built-in way to restrict who can open support requests (often referred to as "support tickets") or who can comment on them, so maintainers either answer everything or manually close, lock, and moderate issues by hand. Sponsorship, meanwhile, offers supporters nothing tangible in return.

### Target Audience

- **Project owners with GitHub Sponsors** — Maintainers who want support requests reserved for the people funding the work, without moderating issues by hand.
- **Contributors and collaborators** — People whose valuable work on the project is recognized with support access, no sponsorship required (members, owners, contributors, and collaborators bypass the gate automatically).
- **Organizations** — Teams running GitHub Sponsors on an organization account who want the same gating on organization-owned repositories (via the `IS_ORGANIZATION` mode).

### Value Proposition

Sponsor Gated Support is a GitHub Action that helps project owners and contributors manage support requests in a way that encourages sponsorship and recognizes valuable work. When an issue with a gated label is opened, it checks the author against your live GitHub Sponsors list, your contributor roster, and an exempt file, then welcomes eligible users or posts a configurable message and closes and locks everyone else. Gating applies only to the issue labels you configure, so bug reports and feature requests can stay freely accessible.

## Product Direction

### Principles

<!-- List the durable product beliefs and trade-offs that should guide future decisions. -->

### Scope

<!-- Define the capabilities and responsibilities that belong to this project. Describe durable boundaries rather than a release-specific checklist. -->

### Explicit Non-Goals

<!-- List responsibilities the project intentionally does not accept, with a short rationale for each. -->

## Product Design

### Core Capabilities

<!-- Describe the major user-facing capabilities and how they work together. -->

### User Experience

<!-- Describe the intended user journey, important interaction expectations, and the experience the project should create. -->

### Domain Model

<!-- Define the durable entities, relationships, states, or concepts that shape the product. Use a diagram or table when it improves clarity. -->

## Positioning

### Alternatives

<!-- Identify realistic alternatives, including doing nothing or using a manual workflow. State what each alternative does well. -->

### Differentiators

| This project                                                                                     | Alternatives                                                               |
|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| Checks live GitHub Sponsors data on every issue event, including tier amount and active status   | Manual cross-checking of sponsor lists, or static allowlists that go stale |
| Gates only the issue labels you configure; bug reports and feature requests stay open            | All-or-nothing approaches such as disabling issues entirely                |
| Moderates through the workflow token, so actions appear as the github-actions bot and not as you | Manual closing and locking that shows up under the maintainer's name       |
| Recognizes contributors and collaborators automatically, and supports an exempt file             | Sponsorship paywalls that ignore non-monetary contributions                |

## Risks and Future

### Risks

<!-- Record assumptions, technical constraints, adoption risks, or product risks that could materially affect success. -->

### Open Questions

<!-- Record unresolved product decisions. Remove an entry after its answer is incorporated into the appropriate canonical section. -->

### Roadmap

<!-- Describe the sequence of outcomes the project should pursue without hard-coding release numbers or dates. Remove an outcome once it ships and describe it in the canonical section that now owns it. -->

### Success Criteria

<!-- Describe the observable outcomes that would indicate the project is succeeding or failing. -->

## Marketing Copy

### Tagline

Ensure that only sponsors and recognized contributors have access to support.

### Elevator Pitch

Sponsor Gated Support is a GitHub Action that helps project owners and contributors manage support requests (often referred to as "support tickets") in a way that encourages sponsorship and recognizes valuable work. It limits issue opening to users who sponsor the project author, appear as contributors, or are listed in an exempt file; everyone else receives a configurable message and their issue is automatically closed and locked. Only the issue labels you choose are gated (default: `support`), so bug reports and feature requests stay freely accessible. To set it up, add the action to your repository, configure secrets and variables, and let the workflow automate your issues.

### Key Features

- **Sponsor-gated issue opening** — Checks the issue author against your live GitHub Sponsors list (fetched via the GraphQL API with pagination) and either posts a welcome message or posts a not-sponsor message, closes, and locks the issue.
- **Contributor recognition** — Members, owners, contributors, and collaborators bypass the sponsorship requirement automatically based on GitHub's author association.
- **Exempt file** — A newline-delimited list of usernames (default: `./SPONSOR_EXEMPT`) grants support access to anyone you choose, no sponsorship required.
- **Label scoping** — Only issues carrying the labels in `ISSUE_LABELS` are gated, so you decide which request types require sponsorship.
- **Sponsorship thresholds** — Require active sponsorships only (`SPONSOR_ACTIVE_ONLY`) and set a minimum monthly tier amount in cents (`SPONSOR_MINIMUM`).
- **Comment moderation** — With `ISSUE_LIMIT_COMMENTER`, comments on gated issues from anyone other than the issue creator, members, owners, contributors, or collaborators are deleted.
- **Lock on close** — With `ISSUE_LOCK_ON_CLOSE`, gated issues are locked as soon as they are closed.
- **Customizable messaging** — Both the welcome message and the not-sponsor message are fully configurable workflow variables.

### Voice

<!-- Record words, phrases, claims, or tones that product and documentation copy should use or avoid. -->

## Glossary

| Term                        | Definition                                                                                                                                                                                                                                                 |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Support request             | An issue asking for help, marked with one of the gated labels configured in `ISSUE_LABELS` (default: `support`). Also called a "support ticket".                                                                                                           |
| Sponsor                     | A user or organization sponsoring the repository owner through GitHub Sponsors, fetched live via the GraphQL `sponsorshipsAsMaintainer` query.                                                                                                             |
| Active sponsor              | A sponsor whose sponsorship is currently active. `SPONSOR_ACTIVE_ONLY` limits gating checks to these.                                                                                                                                                      |
| Exempt file                 | A newline-delimited list of GitHub usernames in the consumer repository (default: `./SPONSOR_EXEMPT`) treated as sponsors without payment.                                                                                                                 |
| Sponsor minimum             | The `SPONSOR_MINIMUM` amount in cents. Sponsors whose tier `monthlyPriceInCents` is below it are treated as non-sponsors.                                                                                                                                  |
| Tier                        | A GitHub Sponsors pricing tier. Its `monthlyPriceInCents` value is compared against the sponsor minimum.                                                                                                                                                   |
| Author association          | GitHub's relationship field on issues and comments (`OWNER`, `MEMBER`, `CONTRIBUTOR`, `COLLABORATOR`, `NONE`, etc.). Insider associations bypass gating.                                                                                                   |
| Personal access token (PAT) | A classic `ghp_` token with `read:org` and `read:user` scopes, used only to fetch sponsors (`GITHUB_PERSONAL_ACCESS_TOKEN`).                                                                                                                               |
| Workflow token              | The `ghs_` token GitHub generates per workflow run (`secrets.GITHUB_TOKEN`), used for all issue moderation so actions appear as the github-actions bot.                                                                                                    |
| Organization mode           | `IS_ORGANIZATION` set to `true`. Sponsors are queried on the organization named by `GITHUB_REPOSITORY_OWNER` instead of the token's own account.                                                                                                           |
| Node ID                     | GitHub's GraphQL global identifier (`node_id`) for an issue or comment, used to target mutations (comment, close, lock, delete).                                                                                                                           |
| result                      | The action's single output. `true` when handling completed or was intentionally skipped, `false` on any failure — including unsupported events, event-handler errors, and orchestrator-level errors (config parsing, sponsor fetch, or unexpected throws). |

## Additional Vision Notes

<!--
Place genuinely project-specific vision material here under descriptive third-level headings.
Do not create additional second-level sections. Prefer a canonical section above whenever one
fits, and do not use this section as a duplicate backlog or implementation log.
-->
