# Sanduq documentation

> Published from [`docs/README.md`](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/README.md) at `835522e`. Edit the source in the repository, not this page.

Sanduq adds delivery processes to [Spec Kit](https://github.com/github/spec-kit) projects: QA, an
application manual, pull requests, GitHub Project sync, diagrams, project memory and a live progress
report. You can use one portable skill, a few extensions, or the managed Workflow that runs them all
from one GitHub issue. Pick that [adoption level](https://github.com/samykabu/sanduq/wiki/Glossary#adoption-level) first, then
install. [When each extension runs](https://github.com/samykabu/sanduq/wiki/When-each-extension-runs) shows where each one fits in the lifecycle.

## Choose an adoption level

| Level | You get | Start here |
| --- | --- | --- |
| 1. Skills only | One task, such as a diagram or a manual, in any supported host. No Spec Kit. | [Skills only](https://github.com/samykabu/sanduq/wiki/Skills-only) |
| 2. One extension | One process added to a Spec Kit project | [One extension](https://github.com/samykabu/sanduq/wiki/One-extension) |
| 3. Pick your extensions | Several standalone processes, such as QA, docs and board sync, with no Workflow | [Pick your extensions](https://github.com/samykabu/sanduq/wiki/Pick-your-extensions) |
| 4. Managed Workflow | One GitHub issue taken to a verified pull request, resumable | [Managed Workflow](https://github.com/samykabu/sanduq/wiki/Managed-Workflow) |

## Start

| Task | Page |
| --- | --- |
| See who Sanduq is for and how success is measured | [Product brief](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/start/product-brief.md) |
| See when each extension runs and what sends work back | [How it runs](https://github.com/samykabu/sanduq/wiki/When-each-extension-runs) |
| Check the tools and versions you need | [Prerequisites](https://github.com/samykabu/sanduq/wiki/Prerequisites) |
| Create or prepare a Spec Kit project | [Set up Spec Kit](https://github.com/samykabu/sanduq/wiki/Set-up-a-Spec-Kit-project) |
| Install on Codex, Claude Code or Claude Desktop, and set recipes | [Install by host](https://github.com/samykabu/sanduq/wiki/Install-by-host) |
| Fix a common problem | [Troubleshooting](https://github.com/samykabu/sanduq/wiki/Troubleshooting) |
| Upgrade, read changelogs, find moved pages | [Upgrades](https://github.com/samykabu/sanduq/wiki/Upgrades-and-changelogs) |

## Extensions

![Product map: Scope is part of Workflow. Workflow, Assure, PR and User Manual require Illustrate; PR uses Assure and User Manual when installed; Workflow uses Progress when installed; Project, Memory and Progress stand alone. Portable skills from sanduq-skills are copied into the Illustrate, User Manual and Workflow extensions and listed by the sanduq marketplace.](https://github.com/samykabu/sanduq/wiki/assets/diagrams-product-map.animated.svg)

Scope requires Workflow and Illustrate. Assure, PR and User Manual require Illustrate, and PR uses
Assure and User Manual when they are installed. Project and Memory need no other extension. The
portable skills come from [sanduq-skills](https://github.com/samykabu/sanduq-skills) and are copied
into the extensions. [Editable source](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/diagrams/product-map.html).

One page per extension: purpose, lifecycle phase, hooks, dependencies, setup, an example and limits.

| Job | Extension | Purpose |
| --- | --- | --- |
| Managed delivery | [Workflow](https://github.com/samykabu/sanduq/wiki/Workflow) | Resumable issue-to-PR dispatcher |
| Managed delivery | [Scope](https://github.com/samykabu/sanduq/wiki/Scope) | Issue scope, prerequisites and decomposition; part of Workflow from 2.0.0 |
| Checks and pull requests | [QA](https://github.com/samykabu/sanduq/wiki/QA-(assure)) (`assure`) | QA readiness analysis and tester walkthrough |
| Checks and pull requests | [Pull requests](https://github.com/samykabu/sanduq/wiki/Pull-requests-(pr)) (`pr`) | Feature docs, PR description and review feedback |
| Documentation | [User Manual](https://github.com/samykabu/sanduq/wiki/User-Manual) | Manuals for the audiences and languages you choose |
| Documentation | [Illustrate](https://github.com/samykabu/sanduq/wiki/Illustrate) | Themed diagrams and charts |
| Tracking and context | [Project sync](https://github.com/samykabu/sanduq/wiki/Project-sync-(project)) (`project`) | GitHub Project board sync |
| Tracking and context | [Progress](https://github.com/samykabu/sanduq/wiki/Progress) | Live, deterministic feature progress report |
| Tracking and context | [Memory](https://github.com/samykabu/sanduq/wiki/Memory) | Project memory and recoverable spec archiving |

## Managed Workflow in depth

| Task | Page |
| --- | --- |
| Follow a feature through every stage | [Worked lifecycle](https://github.com/samykabu/sanduq/wiki/Worked-managed-lifecycle) |
| Resume, upgrade or recover | [Operating guide](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/operating-guide.md) |
| Inspect state, progress and runners | [State, evidence and runners](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/operations.md) |
| Change QA or manual selection, or the CI gate | [Delivery policy](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/delivery-policy.md) |
| Look up stages, state files, schemas, runner policy, utilities, delegation | [Stages](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/stages.md) · [State files](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/state-files.md) · [Schemas](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/schemas.md) · [Runner policy](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/runner-policy.md) · [Utilities](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/utilities.md) · [Delegation](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/delegation.md) · [Development](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/development.md) |

## Reference

| Page | Contents |
| --- | --- |
| [Commands](https://github.com/samykabu/sanduq/wiki/Command-reference) | All 42 commands with an example each, and host syntax |
| [Hooks](https://github.com/samykabu/sanduq/wiki/Hooks-and-the-lifecycle) | Every hook: manifest defaults and the managed Workflow view (generated) |
| [Error codes](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/reference/errors.md) | What each Workflow error code means and the command to run next (generated) |
| [Compatibility](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/reference/compatibility.md) | Hosts, platforms, live-run evidence, tested versions and Spec Kit ranges |
| [Licenses](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/reference/licenses.md) | License per package |
| [Glossary](https://github.com/samykabu/sanduq/wiki/Glossary) | Terms used in these pages |

## Examples

| Example | Page |
| --- | --- |
| Draw a process and choose preset or custom colors | [Illustrate examples](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/illustrate-examples.md) |
| Bound a debate, run parallel reviews, or automate delegation | [Delegate Task examples](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/delegate-examples.md) |
| Compare real manual themes and install your own | [User Manual theme gallery](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/user-manual-examples.md) |

## Example conventions

The examples describe a **synthetic booking application** with Booking, Payments, and Operations
modules. Its GitHub repository is `example-org/booking-app`; issue **412**, titled **Refund approval**,
produces `specs/412-refund-approval/`. A customer requests a refund, an operator approves or rejects
it, and the payment provider returns the settlement result. Repeated approval must not settle twice.

Replace these identifiers with your own. Issue 412, task `T012`, PR 438, and release tags `v2.4.0`
and `v3.0.0` illustrate different identities; they are not live Sanduq records or promised
application behavior. Read your real API contract and tests before documenting the application.

Prompts use **Claude Code `/…` syntax**; Codex uses `$` instead of `/`. See [command names](https://github.com/samykabu/sanduq/wiki/Command-reference#command-names) for other hosts.
Shell commands run in the consumer repository unless a step says **Sanduq checkout**.
Replace angle-bracket placeholders before execution. Screenshots and payloads use synthetic data.

## Maintain and contribute

| Task | Page |
| --- | --- |
| Find the owning source, test packages and submit a change | [Contributing](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/CONTRIBUTING.md) |
| Write or edit these pages | [Style guide](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/style-guide.md) |
| Ship a release train | [Release process](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/start/release-process.md) |
| Find logos and editable illustrations | [Asset index](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/assets/README.md) |
| Look up an exact package contract | [Extension source index](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/extensions/README.md) |
