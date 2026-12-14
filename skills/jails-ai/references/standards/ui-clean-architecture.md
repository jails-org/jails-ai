<!-- Generated from standards/ui-clean-architecture.md by scripts/sync_standards.py. Do not edit directly. -->

# Screen implementation review

Resolve `ui-clean-arch` and read its architecture specification through [the upstream catalog](upstream-skills.md). Use the upstream skill for architectural contracts and source-level verification.

## Deliver a static multi-page application

Use Astro to generate one HTML document per screen for static hosting. Keep route entrypoints in `src/pages/` and screen composition in `src/domain/`. Create domains for the screens the product actually has. Each route delegates to its domain and loads the code that screen needs. Put components and logic used across domains in `src/shared/`.

Navigate between screens with HTML links (`<a href="…">`). Use Jails in the browser to populate dynamic data and handle interactions within the current document. Avoid SPA routers, `pushState` for screen navigation, and `fetch` or AJAX requests for HTML documents or fragments. Data requests can run as needed within each screen.

### Read screen parameters from the URL fragment

Use the path to select the static document and the fragment to carry parameters interpreted by the browser. In `/detalhe/#/abc`, `/detalhe/` selects the document and `abc` identifies the record to display.

Define the fragment parameters each screen accepts. Encode each value when building links, then decode and validate it on read. Handle missing values, invalid values (including malformed encoding), and records that do not exist.

Read the fragment on initial mount and observe `hashchange` for changes within the document. Load data from the appropriate source, such as local storage or an API, and pass the result into Jails component state. On a fragment change, update only that screen's data and state. Prevent superseded responses from replacing the current record. Remove the listener and release any pending work on unmount.

### Verify static delivery in the browser

- Serve the built output on a static server. Open each affected route directly, including links with supported fragments, and inspect the HTML response for that screen's structure.
- Disable or delay JavaScript to inspect the first render. Enable it and verify data, interactions, missing or invalid parameters, unknown records, and fragment changes within the same document where applicable.
- Use the Network panel to confirm that links between screens request HTML documents. Data requests can occur independently as needed by the screen.

## Verify structural boundaries

Before writing markup, record a short map of the screen's meaningful sections, their responsibilities, and their owning component files. In a Starter-Kit application, use Astro entrypoints and follow [the Jails rendering standard](jails-rendering.md) for colocated behavior. Update the map if the design changes.

Before delivery, reconcile the map with the actual source. Check that each mapped section lives in its owning component and that the domain index imports and renders it. Inspect the route and domain index for misplaced section implementations. Correct violations in the affected screen and report the structural component files and the applicable Store, Service, and Entity responsibilities. Verify these boundaries in source even when the build and visual checks pass.

## Organize interactive behavior by capability

Identify operations with their own rules, resources, failures, or lifecycle. Extract each cohesive operation into a named internal module, such as `photo-capture` or `report-export`. Several modules can serve one structural component and share its controller and template. Give a UI unit its own component when independent composition or lifecycle benefits the interface. Keep the structural section map and verify both kinds of boundaries in source.

- Expose operations in the caller's vocabulary, such as `open`, `capture`, `finish`, `cancel`, or `isRunning`. Define how calls report success, failure, and cancellation through return values, promises, or named callbacks. Document what repeated calls do when relevant.
- Keep operational state, permissions, resource handles, concurrency policy, and cleanup inside the owning module. When a result arrives after cancellation, release any resources it carries and discard its UI-facing outcome. Make cleanup safe to call again when closing can be followed by unmounting.
- Keep screen-specific modules beside their owning screen or structural component. Move a module into the appropriate shared area when more than one screen actually uses its contract. Preserve the dependency rules for Stores, Services, and Entities. Modules that coordinate local browser resources can call Services for external integrations.
- Let the controller create and connect the modules, register events, and turn results and failures into UI state. When switching panels, ask the outgoing module to finish or pause as appropriate before starting the next operation. Stop active operations on close and unmount. For persistence or cross-component updates, keep store integration in the controller: dispatch actions with data and observe store state for outcomes.

Apply the same separation by looking at what each project needs to own:

| Screen | Internal modules and their responsibilities |
| --- | --- |
| Media composer | `link-clipboard` handles clipboard access and its failures. `photo-capture` manages permission and the camera stream. `audio-recording` owns recording, temporary files, and playback cleanup. |
| Report workspace | `report-filter` coordinates filter requests through a Service and discards superseded results. `report-export` manages export progress, cancellation, and temporary download resources. |
| Rehearsal controls | `rehearsal-stopwatch` publishes elapsed time and clears its interval. `rehearsal-cue` schedules a cue and clears it when the user changes modes. |

For Jails controller ordering and a complete event-to-template flow, see [the interactive screen example](jails-rendering.md#example-rehearsal-controls).
