> Published from [`docs/scenarios/one-extension.md`](https://github.com/samykabu/sanduq/blob/835522e7056de10857048bd1e55107fb9377f7e0/docs/scenarios/one-extension.md) at `835522e`. Edit the source in the repository, not this page.

**Goal:** add one Sanduq process to a Spec Kit project. The example adds Illustrate and asks for a
diagram from the active feature.

An [extension](https://github.com/samykabu/sanduq/wiki/Glossary#extension) adds versioned commands and, often,
[hooks](https://github.com/samykabu/sanduq/wiki/Glossary#hook) that run at a Spec Kit phase. Every Sanduq extension except
Scope is [standalone](https://github.com/samykabu/sanduq/wiki/Glossary#standalone): it works without Workflow.

## Prerequisites

- A Spec Kit project with the Sanduq catalog registered. See [set up Spec Kit](https://github.com/samykabu/sanduq/wiki/Set-up-a-Spec-Kit-project).
- The tools listed for your extension in [prerequisites](https://github.com/samykabu/sanduq/wiki/Prerequisites).

## Install

```bash
specify extension add illustrate
```

Choose a different extension from the [extension pages](https://github.com/samykabu/sanduq/wiki/Home#extensions). If it
[requires](https://github.com/samykabu/sanduq/wiki/Glossary#requires) another extension, add that one first, or let
`deps.py ensure` offer to add it.

## First prompt

<details>
<summary>Claude Code</summary>

```text
/speckit-illustrate-generate Create a state diagram of refund request, approval, rejection and settlement from specs/412-refund-approval.
```

</details>

<details>
<summary>Codex</summary>

```text
$speckit-illustrate-generate Create a state diagram of refund request, approval, rejection and settlement from specs/412-refund-approval.
```

</details>

## What you will see

An editable HTML diagram in the project theme. Illustrate has no hooks, so it runs only when you ask.

Extensions with hooks behave differently. Assure, User Manual, PR and Project declare optional hooks:
the host asks before it runs them. Assure and Project have an init command that can make their hooks
mandatory. See the [hooks reference](https://github.com/samykabu/sanduq/wiki/Hooks-and-the-lifecycle).

## Next step

Add a second process, such as QA or a manual, with [pick your extensions](https://github.com/samykabu/sanduq/wiki/Pick-your-extensions).

## Who enforces dependencies

Spec Kit does not install `requires.extensions`. Assure, PR and User Manual run `deps.py ensure`
before they use Illustrate. It follows `.specify/extension-dependencies.yml`: `prompt` (the default)
asks you, `auto` installs, and `manual` stops.

## Limits

- Scope is not standalone. It requires Workflow.
- Installing an extension does not [enable](https://github.com/samykabu/sanduq/wiki/Glossary#enabled) its process. Run its
  init command when it has one.
