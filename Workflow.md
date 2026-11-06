> Published from [`docs/extensions/workflow.md`](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/extensions/workflow.md) at `835522e`. Edit the source in the repository, not this page.

**Purpose:** run one GitHub issue from scope to a verified pull request through a resumable
[dispatcher](https://github.com/samykabu/sanduq/wiki/Glossary#dispatcher). Workflow coordinates the other extensions and
can resume in a new session.

| | |
| --- | --- |
| Lifecycle phase | All of them, as sixteen [stages](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/stages.md) |
| Hooks | None of its own; it disables the hooks it owns and runs them as stages ([hooks](https://github.com/samykabu/sanduq/wiki/Hooks-and-the-lifecycle#managed-workflow)) |
| Commands | 13, including `init`, `scope`, `clarify`, `continue`, `finalize`, `status`, `doctor` ([reference](https://github.com/samykabu/sanduq/wiki/Command-reference#workflow)) |
| Requires | Python 3.11 or later, Git, `gh`; installs Scope, Project, PR, Illustrate and selected Assure and User Manual |
| Standalone | Yes; it is the managed level |
| License | MIT |

## Setup

Follow the [managed-workflow scenario](https://github.com/samykabu/sanduq/wiki/Managed-Workflow).

## Example

```text
/speckit-workflow-scope 412 Assess refund approval and continue through implementation under project policy.
/speckit-workflow-clarify Reread issue 412's answers and resume the bound feature.
/speckit-workflow-continue Resume specs/412-refund-approval from its checkpoint.
/speckit-workflow-finalize Finish current checks and documentation; create or update the refund feature's PR.
```

## How it runs

![Workflow sequence: you run workflow.scope on an issue (a Scope panel lists workflow.scope-run, workflow.scope-plan and the five workflow.scope-* hooks); the dispatcher then runs Scope, Specify and Clarify (pausing for questions), Plan and Tasks, Analysis and Implement, Verify and Review with recorded check evidence, and the selected QA and manual documents; you run workflow.finalize to hand off the PR, which is blocked if evidence is stale.](https://github.com/samykabu/sanduq/wiki/assets/diagrams-extension-workflow.animated.svg)

You use four entry points: Scope, Clarify, Continue and Finalize. The dispatcher owns every stage
between them. With [profiles](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/stages.md#profiles-and-tiers) enabled, small features run
a shorter chain: Tasks merges into Plan and Analyze becomes a deterministic lint; the lite tier
runs seven stages, folding Analyze into Plan and Review and Ready into Verify, with no task
sub-issues and no QA or manual stages. With [Memory](https://github.com/samykabu/sanduq/wiki/Memory) installed, the claim also runs Memory's session
check and can return `memory_blocked` or `memory_dispatch` instead of a stage. The dispatcher skill is named `speckit-workflow`. [Editable diagram](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/diagrams/extension-workflow.html).

## Limits

- Merge and deployment need separate authorization.
- Utilities such as `verify-affected` do not claim or complete a stage. Their local results do not
  count as remote CI evidence.
- A schema pass is not acceptance. Runtime checks also enforce identity, freshness and stage order.

Guide: [Workflow README](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/extensions/workflow/README.md). Reference: [stages](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/stages.md),
[state files](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/state-files.md), [schemas](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/schemas.md),
[runner policy](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/runner-policy.md), [utilities](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/utilities.md),
[delegation](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/delegation.md), [development](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/workflow/development.md).
