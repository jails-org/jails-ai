# Page implementation workflow

Use this workflow within the specification workflow whenever creating or modifying a screen. Record requirements in the owning domain folder under the application-root `specification/`, with general/shared information in `specification/readme.md` and verify both visual and functional acceptance criteria.

## Inspect the application and starter examples

Follow [the application discovery and setup workflow](specification.md#locate-the-application-and-understand-the-scope) to establish the application root. Read local instructions, package scripts, installed versions, routes, layouts, components, aliases, and styles from that application.

Before implementing, read the examples already present in the scaffold created from [jails-org/Starter-Kit](https://github.com/jails-org/Starter-Kit). In the reviewed starter, useful examples include:

- `src/pages/index.astro` and `src/domain/home/index.astro`: route delegation and screen composition.
- `src/domain/home/components/hello-world/index.astro` and `index.ts`: markup, namespace registration, controller, model, event handlers, and state-to-DOM behavior.
- `src/shared/main.ts` and the layout: shared startup and genuinely shared components. Do not centralize domain-specific registrations there.
- The component's `test.unit.ts` and `test.integration.ts`: existing testing conventions.

These are navigation hints, not mandatory filenames for every project. Inspect their actual contents and neighboring implementations. If examples were moved or removed, locate equivalent project examples. If the needed example is absent, fetch it from Starter-Kit using the [remote resolution procedure](standards/upstream-skills.md#load-upstream-guidance-on-demand) and record the commit used. Do not pretend the starter demonstrates stdlib modules absent from its examples.

Reuse the scaffold's composition, event, and lifecycle patterns where
compatible with current contracts. Follow the shared
[Jails rendering standard](standards/jails-rendering.md) for component-owned
registration. Place the registration script immediately before the opening tag
of the custom element in the owning `.astro` file. Do not copy unrelated demo content, centralized domain
registration, arbitrary Tailwind values, or incidental patterns that conflict
with jails-ai standards. Do not add a second application startup or register a
component twice.

## Load architecture and implementation guidance

Read [the upstream skill catalog](standards/upstream-skills.md), resolve and read `ui-clean-arch`, `jails`, and `jails-stdlib`, and load their task-relevant references. In particular, read the architecture specification, Jails mental model and component conventions, and references for each stdlib module used.

Read [the shared Tailwind standard](standards/tailwind.md) before creating or modifying styles. Use built-in classes; visual fidelity does not authorize customizations. If a required design detail conflicts with this standard, explain the constraint and obtain explicit developer direction before customizing.

When considering `jails.stdlib/cancelable`, read its module reference at the revision resolved through the upstream catalog. Check the installed contract before relying on it for stale results or deciding how to abort pending I/O.

Use `ui-clean-arch` for application organization, `jails` for component behavior, and `jails-stdlib` for module contracts. Check examples against installed package versions. If required guidance is inaccessible, follow the catalog's resolution procedure rather than inventing APIs.

Read [Jails store conventions](standards/jails-store.md) for shared or persisted state. For component migrations, follow the [rendering migration and browser checks](standards/jails-rendering.md#migrate-and-verify-existing-components).

## Shared SVG and icon convention

Read and apply [the shared SVG and icon standard](standards/icons.md) before creating or modifying UI. Inspect and reuse `src/shared/components/icon/index.astro` and `public/icons/` from the scaffold, or recreate the component using the base repository's pattern if absent. Render SVGs through that component. When adapting existing HTML, extract embedded SVGs into the corresponding asset files and replace them with Icon usages. Verify asset resolution and rendered appearance before delivery.

## Map the architecture before writing markup

Read and apply [the shared UI Clean Architecture acceptance criteria](standards/ui-clean-architecture.md), including [static MPA routing and fragment parameters](standards/ui-clean-architecture.md#deliver-a-static-multi-page-application). Reading the upstream `ui-clean-arch` skill and its architecture specification is a prerequisite to implementing the page; do not proceed with page code if those required sources are unavailable.

Before implementation, record a concise section-to-file map: the screen domain, each meaningful structural section, its component entrypoint, and the responsibilities requiring Store, Services, or Entities. Derive sections from context and purpose, not just visual containers. Resolve this decomposition from the inputs without asking the user to design the architecture.

Implement the page through these boundaries from the start. Do not build the entire screen in one Astro/HTML file as an intermediate shortcut and leave extraction for later. The route delegates, the domain index composes, and section Components own their markup and local behavior. A static page still requires structural decomposition; absence of JavaScript does not make section boundaries optional.

For each section that combines interactive operations, record their [internal module boundaries](standards/ui-clean-architecture.md#organize-interactive-behavior-by-capability) alongside the section map. Identify each operation's public contract, resource owner, and close or unmount behavior. Use [the rehearsal controls example](standards/jails-rendering.md#example-rehearsal-controls) to connect the modules in `main` and trace results through `state.set` to the template. Before delivery, follow the same path in the actual source and exercise success, failures, mode changes, close, and unmount where applicable.

## Image-based references

For screenshots or layout images, read [the visual reproduction workflow](visual-reproduction.md). Measure the reference before coding, reproduce its content and geometry within the shared standards, and use controlled browser captures and regional comparisons to correct discrepancies. A passing build or a subjective visual estimate does not establish 95% similarity.

## Build the page

1. Implement the section-to-file map: create a folder and index entry for each structural Component, then import and render those Components in the domain entrypoint. Keep the route thin and the domain index focused on composition, following the application's Astro conventions. Reuse shared layouts and components where their contracts fit; do not move screen-exclusive resources into shared or import another domain.
2. Implement the layout, content hierarchy, responsive behavior, and assets from the inspected references using semantic markup and built-in Tailwind classes. Match observable spacing, typography, colors, and states within the shared styling constraint. Use existing assets when available; disclose placeholders rather than presenting invented assets or copy as supplied requirements.
3. Implement actual interactions with Jails using the scaffold's working patterns. Use native controls, accessible names, keyboard interaction, visible focus, and appropriate form feedback. Connect visible controls to the specified behavior rather than leaving decorative actions.
4. Keep purely local state in its component. For cross-component propagation or persistence, use the screen Store and architecture contracts. Keep external integrations in Services and data adaptation in Entities. Do not create empty layers merely to mirror a folder diagram. Apply the upstream rules for co-located TypeScript types.
5. Prefer suitable stdlib modules for the required behavior after reading their contracts. Import public subpaths, bridge Store subscriptions to component state explicitly, and release subscriptions, timers, and external resources on unmount. Do not add modules or infrastructure without a requirement.
6. Use existing integration contracts. If real data is unavailable, identify the missing contract; use an explicitly disclosed fixture only when suitable for the requested preview. Do not fabricate a working backend, authentication, persistence, or submission success.

## Verify static delivery

Run the [static delivery browser checks](standards/ui-clean-architecture.md#verify-static-delivery-in-the-browser) and [initial rendering checks](standards/jails-rendering.md#prevent-initially-closed-ui-from-flashing) alongside the screen's visual and functional acceptance checks. Report the routes and flows exercised and any verification limits.

