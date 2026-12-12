# Hoplite

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Hoplite is a cloud coding-agent platform (Y Combinator S26). You connect a GitHub repository, describe a task in a thread, and an autonomous agent does the work inside an isolated, cloned dev environment (a "sandbox") — reading and editing code, running your test suite, starting your dev server, verifying changes in a built-in browser, and opening a pull request when it's done. Runs stream live into the thread with inline approvals for sensitive actions, a diff view, and a PR rail that tracks checks, reviews, and unresolved comments. Hoplite runs a lineup of OpenAI (GPT-5.6 family, GPT-5.3 Codex) and Anthropic (Fable 5, Opus 4.8, Sonnet 4.6, Haiku 4.5) models, bills on prepaid credits via Stripe, and integrates with GitHub, Slack, Linear, and customer-hosted MCP servers. It also exposes its own hosted MCP server and a CLI so you can drive Hoplite from Claude Code, Cursor, or any MCP client. Founded 2026 in San Francisco by Ryan Morrissey and Bence Redmond.

**Areas:** Company · Coding Agents · Developer Tools · AI Agents · Cloud Development Environments · DevOps · MCP · Pull Requests · Software Automation · GitHub

## Hoplite on APIs.io

Everything profiled for Hoplite is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/hoplite/](https://apis.io/providers/hoplite/)** — or go straight to one of the APIs or properties below.

### APIs (24)

- [Hoplite Attachments API](https://apis.io/apis/hoplite/hoplite-attachments-api/) — Stage, confirm, and download thread attachments.
- [Hoplite Automations API](https://apis.io/apis/hoplite/hoplite-automations-api/) — Configure scheduled or webhook-triggered work and inspect executions.
- [Hoplite Billing and usage API](https://apis.io/apis/hoplite/hoplite-billing-and-usage-api/) — Read plan limits, credit balances, and usage attribution.
- [Hoplite Diffs and checkpoints API](https://apis.io/apis/hoplite/hoplite-diffs-and-checkpoints-api/) — Review code changes and restore saved workspace state.
- [Hoplite Environment variables API](https://apis.io/apis/hoplite/hoplite-environment-variables-api/) — Manage encrypted project environment variables.
- [Hoplite Events API](https://apis.io/apis/hoplite/hoplite-events-api/) — Replay durable events and stream live progress.
- [Hoplite Linear API](https://apis.io/apis/hoplite/hoplite-linear-api/) — Read the Linear installation and route Linear issues into projects and repositories.
- [Hoplite MCP servers API](https://apis.io/apis/hoplite/hoplite-mcp-servers-api/) — Manage external tool servers and their configuration.
- [Hoplite Messages API](https://apis.io/apis/hoplite/hoplite-messages-api/) — Read, append, and export thread conversations.
- [Hoplite Models API](https://apis.io/apis/hoplite/hoplite-models-api/) — Discover authorized models and execution capabilities.
- [Hoplite Operation receipts API](https://apis.io/apis/hoplite/hoplite-operation-receipts-api/) — Reconcile the outcome of idempotent API writes.
- [Hoplite Previews API](https://apis.io/apis/hoplite/hoplite-previews-api/) — Start managed previews for repository-backed threads and issue preview access.
- [Hoplite Projects API](https://apis.io/apis/hoplite/hoplite-projects-api/) — Create and configure projects and their repository bindings.
- [Hoplite Pull request review API](https://apis.io/apis/hoplite/hoplite-pull-request-review-api/) — Configure when the review loop fixes feedback and which reviewer apps it trusts.
- [Hoplite Pull requests API](https://apis.io/apis/hoplite/hoplite-pull-requests-api/) — Create, inspect, and merge PRs and configure their review loops.
- [Hoplite Repositories API](https://apis.io/apis/hoplite/hoplite-repositories-api/) — Discover connected repositories, branches, and repository configuration.
- [Hoplite Runs API](https://apis.io/apis/hoplite/hoplite-runs-api/) — Inspect execution state, activity, and failures; stop or retry work.
- [Hoplite Service accounts API](https://apis.io/apis/hoplite/hoplite-service-accounts-api/) — Organization identities, permissions, and credential lifecycle.
- [Hoplite Skills API](https://apis.io/apis/hoplite/hoplite-skills-api/) — Manage organization skills available to every agent.
- [Hoplite Swarms API](https://apis.io/apis/hoplite/hoplite-swarms-api/) — Create and direct swarms: coordinators that plan work, run it across child threads, and report back.
- [Hoplite System API](https://apis.io/apis/hoplite/hoplite-system-api/) — Check service health and discover the available API capabilities.
- [Hoplite Threads API](https://apis.io/apis/hoplite/hoplite-threads-api/) — Create and manage conversations and their execution configuration.
- [Hoplite Webhooks API](https://apis.io/apis/hoplite/hoplite-webhooks-api/) — Manage event subscriptions, signing secrets, and deliveries.
- [Hoplite Workspaces API](https://apis.io/apis/hoplite/hoplite-workspaces-api/) — Inspect recovery options and recover a thread workspace.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Hoplite Webhooks](https://apis.io/asyncapis/hoplite/hoplite-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [hoplite](https://apis.io/servers/hoplite/hoplite/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Hoplite Agentic Access](https://apis.io/agentic-access/hoplite/hoplite-agentic-access/)

#### JSON Schema (20)

The data models the API reads and writes.

- [AppendThreadMessageRequest](https://apis.io/schemas/hoplite/hoplite-append-thread-message-request/)
- [BranchesResponse](https://apis.io/schemas/hoplite/hoplite-branches-response/)
- [createMcpServerRequestschema0](https://apis.io/schemas/hoplite/hoplite-create-mcp-server-requestschema0/)
- [createMcpServerResponseschema0](https://apis.io/schemas/hoplite/hoplite-create-mcp-server-responseschema0/)
- [CreateProjectRequest](https://apis.io/schemas/hoplite/hoplite-create-project-request/)
- [CreateThreadRequest](https://apis.io/schemas/hoplite/hoplite-create-thread-request/)
- [getApiOperationResponseschema0](https://apis.io/schemas/hoplite/hoplite-get-api-operation-responseschema0/)
- [getThreadRunStateResponseschema0](https://apis.io/schemas/hoplite/hoplite-get-thread-run-state-responseschema0/)
- [GitHubInstallationsResponse](https://apis.io/schemas/hoplite/hoplite-git-hub-installations-response/)
- [GitHubRepositoriesResponse](https://apis.io/schemas/hoplite/hoplite-git-hub-repositories-response/)
- [Health](https://apis.io/schemas/hoplite/hoplite-health/)
- [listAutomationExecutionsResponseschema2](https://apis.io/schemas/hoplite/hoplite-list-automation-executions-responseschema2/)
- [listMcpServersResponseschema0](https://apis.io/schemas/hoplite/hoplite-list-mcp-servers-responseschema0/)
- [MessagesResponse](https://apis.io/schemas/hoplite/hoplite-messages-response/)
- [RepositoryInspectionResponse](https://apis.io/schemas/hoplite/hoplite-repository-inspection-response/)
- [runAutomationResponseschema2](https://apis.io/schemas/hoplite/hoplite-run-automation-responseschema2/)
- [ThreadsResponse](https://apis.io/schemas/hoplite/hoplite-threads-response/)
- [TranscriptExport](https://apis.io/schemas/hoplite/hoplite-transcript-export/)
- [updateMcpServerRequestschema0](https://apis.io/schemas/hoplite/hoplite-update-mcp-server-requestschema0/)
- [updateMcpServerResponseschema0](https://apis.io/schemas/hoplite/hoplite-update-mcp-server-responseschema0/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Hoplite Context](https://apis.io/jsonld/hoplite/hoplite-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Hoplite API Rules](https://apis.io/rules/hoplite/hoplite-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Hoplite Authentication](https://apis.io/security/hoplite/hoplite-authentication/)
- [Hoplite Domain Security](https://apis.io/security/hoplite/hoplite-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Hoplite Plans Pricing](https://apis.io/plans/hoplite/hoplite-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://hoplite.sh)
- [Documentation](https://hoplite.sh/docs)
- [Getting started](https://hoplite.sh/docs/getting-started)
- [API reference](https://hoplite.sh/llms.txt)
- [Pricing](https://hoplite.sh/pricing)
- [Sign up](https://hoplite.sh/signup)
- [Changelog](https://hoplite.sh/changelog)
- [Blog](https://hoplite.sh/blog)
- [Terms of service](https://hoplite.sh/terms)
- [Privacy policy](https://hoplite.sh/privacy)
- [Status](https://status.hoplite.sh)

## API Evangelist rating

**Kin Score 34.9** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 39.0 |
| Contract governance | 4.5 |
| Operational transparency | 26.2 |
| Developer ergonomics | 52.4 |
| Access clarity | 19.1 |

**Agent readiness 46.8** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | documented (partial credit) |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 10.8** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/hoplite/](https://apis.io/providers/hoplite/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Hoplite: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/hoplite/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
