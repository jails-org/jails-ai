<!-- Generated from standards/jails-store.md by scripts/sync_standards.py. Do not edit directly. -->

# Jails store conventions

Keep ephemeral UI state in its owning component. Use a store for cross-component
coordination or persistence where the application architecture calls for it.
Resolve [the upstream Jails and stdlib guidance](upstream-skills.md) and verify
the installed store's public exports, action and dispatch return contracts,
subscription behavior, and cleanup before implementing.

- Components dispatch named actions with data payloads and render from the
  latest store snapshot. Initialize from the current snapshot, subscribe to
  changes, publish the relevant values with component `state.set`, and
  unsubscribe on unmount. Keep store ownership and consumer cleanup separate.
- Communicate results through state, including updated data and any pending,
  success, or error state the UI needs. Keep callbacks, `resolve`, and
  `reject` out of payloads. Handle persistence and services in actions or in
  private functions they call. Clear stale errors when retrying and retain any
  input the user needs to retry.
- Define actions in `actions.ts` and export each directly under its dispatched
  uppercase name, including internal success and failure actions. Export only
  dispatchable actions from that module. Pass `import * as actions` directly to
  `Store(initialState, actions)`.
- Use the action context's `dispatch` for subsequent transitions. With
  `jails.stdlib/store` 2.2.3, actions return a partial state synchronously.
  Start I/O from the action and dispatch its result when it settles. Awaiting
  the initial dispatch does not await that I/O. For overlapping requests,
  choose a policy appropriate to the operation, such as blocking duplicate
  saves or ignoring superseded results.

## Example: save an item

This example uses Jails 6.10.0 and jails.stdlib 2.2.3. The existing service
`saveItem({ title })` resolves with `{ id, title }` or rejects on failure. The
updated collection signals success, and the store records an error the user
can retry. Types and import aliases can follow the application.

```js
// store/actions.ts
import { saveItem } from '../services/items'

export const SAVE_ITEM = (state, { title }, { dispatch }) => {
  if (state.saving) return

  void persistItem(title, dispatch)
  return { saving: true, error: '' }
}

export const SAVE_ITEM_SUCCEEDED = (state, { item }) => ({
  items: [...state.items, item],
  saving: false,
})

export const SAVE_ITEM_FAILED = (_state, { message }) => ({
  saving: false,
  error: message,
})

const persistItem = async (title, dispatch) => {
  try {
    const item = await saveItem({ title })
    void dispatch('SAVE_ITEM_SUCCEEDED', { item })
  } catch {
    void dispatch('SAVE_ITEM_FAILED', { message: 'Could not save the item. Try again.' })
  }
}
```

```js
// store/index.ts
import { Store } from 'jails.stdlib/store'
import * as actions from './actions'

const initialState = {
  items: [],
  saving: false,
  error: '',
}

export const store = Store(initialState, actions)
```

```js
// components/item-form/item-title.ts
export const escapeItemTitle = (title) => title
  .replaceAll('&', '&amp;')
  .replaceAll('<', '&lt;')
  .replaceAll('>', '&gt;')
  .replaceAll('"', '&quot;')
  .replaceAll("'", '&#39;')
```

```js
// components/item-form/index.ts
import { store } from '../../store'
import { escapeItemTitle } from './item-title'

export default function itemForm({ main, on, state, unmount }) {

  main(() => {
    on('submit', 'form', submitItem)
    connectStore()
  })

  const submitItem = (event) => {
    event.preventDefault()
    const title = String(new FormData(event.delegateTarget).get('title') ?? '').trim()
    if (!title) return

    void store.dispatch('SAVE_ITEM', { title })
  }

  const connectStore = () => {
    const unsubscribe = store.subscribe(renderStore)
    unmount(unsubscribe)
    renderStore(store.getState())
  }

  const renderStore = ({ items, saving, error }) => {
    state.set({
      items,
      saving,
      error,
    })
  }
}

export const model = {
  items: [],
  saving: false,
  error: '',
}

export const view = ({ items }) => ({
  count: items.length,
  rows: items.map(({ title }) => ({ title: escapeItemTitle(title) })),
})
```

```astro
<script>
  import { register } from 'shared/main'
  import * as ItemForm from './index'

  register('item-form', ItemForm)
</script>

<item-form>
  <form>
    <label>
      Title
      <input name="title" required html-static />
    </label>
    <button type="submit" html-disabled="saving">Save item</button>
  </form>
  <div aria-live="polite">
    <template>
      <p html-if="saving">Saving…</p>
      <p html-if="error">{'{{ error }}'}</p>
      <p>Saved items: {'{{ count }}'}</p>
      <ul>
        <li html-for="row in rows">{'{{ row.title }}'}</li>
      </ul>
    </template>
  </div>
</item-form>
```

This example assumes developer approval to hide the dynamic feedback and results
until Jails starts. Before adding a native `<template>`, follow the
[initial rendering guidance](jails-rendering.md#prevent-initially-closed-ui-from-flashing).

In Astro markup, use an Astro string expression for Jails curly-brace
interpolation so Astro emits it literally. The `error` above comes from fixed
application copy. Escape it at the presentation boundary if it later accepts
external text. The browser owns the static input's draft, so feedback updates
preserve edits and allow resubmission. If a product requires clearing the
draft on success, tie the reset to that confirmed transition. Follow the
[rendering migration checks](jails-rendering.md#migrate-and-verify-existing-components)
for forms, attachments, focus, and browser validation.

To migrate an existing form whose submit handler appends a row or writes an
error into the DOM, keep the native form and its submit event. Move the save
to `SAVE_ITEM` and replace the row insertion, count update, and error write
with the bindings above. If the existing form supports attachments, pass the
selected files as payload data when the store and service support them. Keep
the file input and preview available on failure. On confirmed success or
explicit removal, update the preview state and clear the native file input
according to the existing behavior. Preserve any intentional focus movement
after the corresponding state update has rendered.
