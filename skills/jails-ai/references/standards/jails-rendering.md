<!-- Generated from standards/jails-rendering.md by scripts/sync_standards.py. Do not edit directly. -->

# Jails component rendering and Astro registration

Resolve the `jails` skill through [the upstream catalog](upstream-skills.md). Use its component conventions, Component API, and rendering references when implementing and reviewing Jails code.

## Keep behavior registration with its Astro component

Each interactive Astro Component owns the Jails behavior for its section. Its
own `.astro` entrypoint must import `register` from `shared/main` and the
colocated controller as a namespace. Register the matching custom-element tag
in an Astro `<script>` immediately before the custom element’s opening tag.
Follow the Starter-Kit pattern: `src/shared/main.ts` re-exports `register`
from `jails-js`.

```astro
<script>
	import { register } from 'shared/main'
	import * as WeatherSearch from './index'

	register('weather-search', WeatherSearch)
</script>

<weather-search>
	<!-- Markup content -->
</weather-search>
```

Keep the shared startup entrypoint domain-agnostic. It may expose `start()` and
register genuinely shared components, but it must not import or register
screen-specific controllers. For example, `src/shared/main.ts` should not
contain a list of domain component modules. The layout remains responsible for
calling `start()` after the screen has composed its Components.

This boundary keeps domain imports with their owning Components and prevents
shared code from depending on a screen. Verify that every interactive
Component registers exactly once and that its registration script runs before
Jails `start()`; an integration test that checks mounting and interaction is a
useful confirmation.

## Render application state through the Template System

Place the structure Astro can deliver in the initial HTML, including navigation,
headings, labels, and controls. Write markup directly in the component by
default. Attribute bindings alone do not require a native `<template>`.

Declare the component's presentation in its Astro/HTML markup or supported
Jails template. Use the installed version's bindings for lists, conditions,
text, classes, and attributes. For Jails 6.10.0 these include `html-for`,
`html-if`, interpolation, `html-class`, and attribute bindings such as
`html-disabled`. Keep the controller responsible for events and state updates.
Use `state.set` for changes and derive presentation values in `view` where
appropriate. Lists, counts, messages, previews, visibility, and control states
all follow this path. Avoid assembling HTML strings, creating elements, or
mutating text, classes, attributes, or visibility in event handlers to display
application state.

Use native APIs for operations that require an actual element, such as
`focus()`, opening a file picker, clearing a file input, or connecting a
`MediaStream` through `srcObject`. Keep the surrounding UI and its feedback
bound to state. When a binding cannot express a native property, document the
specific property and lifecycle that require imperative handling. Await
`state.set` before focusing a target that the update creates. Preserve
third-party DOM ownership using the installed version's static-region support
and release resources on unmount.

Check the installed renderer's escaping for text and quoted attributes.
Jails 6.10.0 interpolates expression values into HTML without automatic
escaping. Escape untrusted strings for the specific HTML context before
interpolation, at the presentation boundary, and keep original values in
component and store state. Check URL schemes and origins as appropriate
before escaping URL attributes. Limit class bindings to known class names.
Never interpolate untrusted content as markup, an event handler, or code.

For shared or persisted data, follow [Jails store conventions](jails-store.md)
and its event-to-template example.

## Connect internal modules in the controller

Use the [capability boundaries](ui-clean-architecture.md#organize-interactive-behavior-by-capability)
to decide which operations belong in internal modules. Apply these project
conventions when creating or refactoring controllers that use `main`:

- Register events in `main` by passing references to named handlers. Define
  those handlers below the `main` call in the same component body.
- Keep multiline function definitions below `main`. This project allows an
  auxiliary function above `main` when its entire definition fits legibly on
  one physical line.
- Create dependencies once per component instance with `const` before `main`
  when their creation is safe before mounting. If a dependency requires a
  one-line helper at creation time, define the helper above `main` and pass
  its reference to the factory. Reserve `let` for values that change during
  the component lifecycle. Avoid a `let` above `main` whose sole assignment
  is inside `main`.
- Keep mount-dependent work in `main`, including event registration and store
  subscriptions. Call a named helper from `main` when that work needs local
  declarations or branching. When a subscription returns a cleanup function,
  pass it directly to `unmount` if the API supports it.
- Preserve event behavior and the order of initialization and cleanup when
  refactoring. Move dependency creation before `main` only when doing so
  preserves the order of observable operations.

### Example: rehearsal controls

The rehearsal screen composes a controls section alongside its other sections.
In this example, the developer approved a native `<template>` for the conditional controls region.
The controls share one Jails host, controller, and template. Place these four
files together in the owning `components/rehearsal-controls/` directory.
Both modules report results through named callbacks. Starting a mode replaces
its previous run, and cancelling either mode stops its pending work.

```js
// rehearsal-stopwatch.js
export const createStopwatch = (reportSeconds) => {
  let interval

  const start = () => {
    cancel()
    const startedAt = performance.now()
    interval = setInterval(() => {
      reportSeconds(Math.floor((performance.now() - startedAt) / 1000))
    }, 1000)
  }

  const cancel = () => {
    clearInterval(interval)
  }

  return { start, cancel }
}

// rehearsal-cue.js
export const createCue = (reportReady) => {
  let timeout

  const start = () => {
    cancel()
    timeout = setTimeout(reportReady, 3000)
  }

  const cancel = () => {
    clearTimeout(timeout)
  }

  return { start, cancel }
}
```

```js
// index.js
import { createStopwatch } from './rehearsal-stopwatch'
import { createCue } from './rehearsal-cue'

export default function rehearsalControls({ main, on, state, unmount }) {

  const setMessage = (message) => state.set({ message })
  const showElapsed = (seconds) => setMessage(`Elapsed: ${seconds} s`)
  const showCueReady = () => setMessage('Cue ready')
  const stopwatch = createStopwatch(showElapsed)
  const cue = createCue(showCueReady)

  main(() => {
    on('click', '[data-stopwatch]', startStopwatch)
    on('click', '[data-cue]', startCue)
    on('click', '[data-close]', closeControls)
    unmount(stopOperations)
  })

  const startStopwatch = () => {
    cue.cancel()
    stopwatch.start()
    showElapsed(0)
  }

  const startCue = () => {
    stopwatch.cancel()
    cue.start()
    setMessage('Cue in three seconds')
  }

  const closeControls = () => {
    stopOperations()
    state.set({
      open: false,
      message: '',
    })
  }

  const stopOperations = () => {
    stopwatch.cancel()
    cue.cancel()
  }
}

export const model = {
  open: true,
  message: '',
}
```

```astro
<!-- index.astro -->
<script>
  import { register } from 'shared/main'
  import * as RehearsalControls from './index.js'

  register('rehearsal-controls', RehearsalControls)
</script>

<rehearsal-controls>
  <template>
    <section html-if="open" aria-label="Rehearsal controls">
      <button type="button" data-stopwatch>Start stopwatch</button>
      <button type="button" data-cue>Schedule cue</button>
      <button type="button" data-close>Close controls</button>
      <p role="status">{'{{ message }}'}</p>
    </section>
  </template>
</rehearsal-controls>
```

Clicking **Schedule cue** stops the stopwatch and publishes the pending
message with `state.set`. The cue callback publishes the ready message and
the template renders it in the status region. Closing hides the controls and
stops both timers. Unmounting runs the same cleanup without updating UI state.
These timers only report local progress and completion. For a fallible
operation, also define how the module reports failures and let the controller
map those outcomes to feedback. If the result needs persistence, the controller
dispatches it as data and renders the outcome from the store subscription.

## Prevent initially closed UI from flashing

In server-rendered or static HTML, Jails directives such as `html-if` and `html-class` are not applied by the browser before Jails initializes. A modal, backdrop, or empty styled notice can therefore appear briefly even when its initial Jails state is closed or empty.

Inspect the first render before Jails starts. If a region can flash or show incorrect information, such as a closed modal or a premature error, describe the observed problem to the developer and ask whether they want to hide that region with a native `<template>`. With approval, wrap only the affected region. Keep the registered host in the initial HTML and apply conditional visibility to the rendered content.

For example, with a registered `app-modal` whose model starts with `open: false`:

```html
<app-modal>
  <template>
    <div data-modal-overlay class="modal-overlay" html-class="open ? 'visible' : 'hidden'">
      <div role="dialog" aria-modal="true">
        <!-- Modal content and close control -->
      </div>
    </div>
  </template>
</app-modal>
```

The classes are illustrative: use the application's existing styles and ensure the closed state actually hides the overlay. Keep the backdrop, dialog, and any visible styling inside the template; an overlay on the component host can still flash. If backdrop dismissal previously compared the click target with the host, update it to compare with the rendered overlay instead. Preserve opening, closing, focus handling, keyboard behavior, and cleanup.

For an approved template around a conditional notice, place the notice and its `html-if` inside the template.

Verify the initial HTML with JavaScript disabled or delayed: the overlay, dialog, and conditionally hidden notices must not appear. Then enable JavaScript and test the initial closed state and the relevant open, close, backdrop, keyboard, and focus interactions. Check the installed Jails version and component patterns before applying this approach.

## Migrate and verify existing components

1. Inventory rendered states and the events producing them, then move each
   presentation update to a template binding backed by local or shared state.
   Keep the component's registration and verify any replaced selectors,
   callers, and bindings.
2. Preserve form defaults, live edits, validation, and submission behavior.
   Keep browser-owned fields stable across renders where appropriate. If
   edits must also be restored from state, verify the installed binding's
   effect on the live property and caret. Use a narrowly documented native
   property update if necessary.
3. Preserve focus targets and return focus after closing transient UI. Keep
   selected files, previews, and draft values available after a failed save.
   Clear fields or release preview URLs when the user removes an attachment,
   when a confirmed success resets the draft, or during applicable cleanup.
   Verify that a retry dispatches the expected payload.
4. Run the application's build and existing tests. Exercise the affected
   route in a browser, including mount and unmount, relevant form and
   keyboard interactions, list and preview updates, pending and disabled
   controls, errors and retries, and initial SSR/SSG visibility when applicable.
   Report the commands and flows actually tested and any verification limits.
