---
name: jails-ai
description: Open a contextual workflow menu when explicitly invoked as jails-ai. Set up Jails.ai applications, specify and implement screens or document existing behavior, create mock responses, improve frontend performance, and save reusable project guidance.
---

# Jails.ai

Use the developer's request, supplied materials, and current project to select and run the relevant Jails.ai workflows. Accept `$jails-ai` or `/jails-ai` where the client supports that syntax.

## Discover available workflows

Infer the relevant project and task from the conversation, attachments, and nearby files. Use this index to find candidate workflows. Read their relevant sections to identify modes, prerequisites, and deliverables before offering actions.

| When the developer wants to | Read |
| --- | --- |
| Create an application foundation from the Starter-Kit | [Setup](references/setup.md) |
| Specify and implement a screen or behavior, or extract documentation from an existing application | [Specification](references/specification.md) |
| Create JSON fixtures for dynamic screen data | [Mock responses](references/mock-responses.md) |
| Investigate or improve frontend performance | [Performance](references/performance.md) |
| Save or update durable project conventions | [Project guidance](references/project-guidance.md) |

Use [the project extensions standard](references/standards/project-extensions.md) to discover applicable conventions and capture confirmed guidance during another workflow.

## Choose with minimal input

- On every new explicit invocation through `$jails-ai`, `/jails-ai`, or the client's skill picker, open the contextual menu and wait for a click before running a workflow. Open it even when the developer includes a complete request. Recommend the matching action or actions and carry forward the supplied answers and materials. Treat the selection and related follow-ups as part of the same invocation.
- When the skill is applied implicitly, open the menu if the goal is ambiguous. Proceed directly if the request already identifies the workflow and scope.
- Use short action labels in the user's language. Put the most relevant actions first and include a brief consequence where it helps the user decide. If only one workflow fits, offer it with a clickable cancel option. For example, rank setup first in an empty workspace and offer mocks alongside implementation only when the screen needs dynamic data.
- Use a structured picker with radio buttons for competing interpretations of the same deliverable and checkboxes for compatible, independently useful actions. Offer an explicitly supported combined mode as one option when it has its own workflow. Require an explicit selection before proceeding.
- If checkboxes are unavailable, let the developer include or skip each action with clickable single-choice controls. If the client cannot present a required choice through clickable controls, explain the limitation and pause that decision. Never substitute a chat menu that requires typing numbers, commands, or option labels.
- Keep text entry out of selection prompts wherever the client allows. Ask for text separately only when a workflow needs a value the developer must supply, such as a destination path or a custom requirement. If a different goal is a relevant option, offer it as a clickable choice and request its description only after it is selected.
- Make no scope-dependent changes before resolving a required choice. Ask follow-up questions only for missing inputs required by the chosen workflow or for decisions that materially affect the result.

## Run the selected workflows

Read and follow each selected workflow and its applicable references directly. Carry forward the selected mode, project, scope, source materials, and answers so the developer does not have to re-enter them.

Apply the same clickable-choice rules to follow-up questions in every workflow. Preserve the required decisions and collect any necessary free-form values separately.

Order workflows by their actual dependencies. For example, set up a requested new application before writing into it, and resolve an agreed response contract before implementing a screen that relies on it. Preserve each workflow's authorization and verification requirements. Share existing findings between workflows and report the resulting deliverables and any blocked steps together.

For workflows that create or modify shared state, read [Jails store conventions](references/standards/jails-store.md) before implementation.

For workflows that create or modify UI, read [the SVG and icon standard](references/standards/icons.md) and [the Jails rendering standard](references/standards/jails-rendering.md) before implementation. Read [the Tailwind standard](references/standards/tailwind.md) before styling and [UI Clean Architecture](references/standards/ui-clean-architecture.md) before screen work. Verify the actual component boundaries before delivering screen changes. Resolve upstream Jails guidance through [the upstream catalog](references/standards/upstream-skills.md), including the stdlib reuse checks when creating or editing components.

For screens and components with several interactive capabilities, apply [the internal module boundaries](references/standards/ui-clean-architecture.md#organize-interactive-behavior-by-capability) and review [the Jails controller and template example](references/standards/jails-rendering.md#example-rehearsal-controls).
