<!-- Generated from standards/ui-clean-architecture.md by scripts/sync_standards.py. Do not edit directly. -->

# Screen implementation review

Resolve `ui-clean-arch` and read its architecture specification through [the upstream catalog](upstream-skills.md). Use the upstream skill for architectural contracts and source-level verification.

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
