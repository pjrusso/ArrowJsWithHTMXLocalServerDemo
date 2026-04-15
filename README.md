# HTMX + Arrow-JS demo

This demo is designed as a practical handover/reference sample for **server-rendered apps with interactive islands**.

It aims to show a realistic, maintainable pattern instead of a tangle of Razor markup and jQuery event handlers.

## What it demonstrates

- **Real htmx HTTP requests** to a tiny Python server
- **HTML fragment swapping** into a target panel
- **Arrow-JS local enhancement** after each swap
- **Computed values** with `reactive(() => ...)`
- **Watchers** with `watch(...)`
- **Template-heavy local rendering** with `html\`...\``
- **nextTick()** for post-render DOM access (e.g. auto-focus after adding items)
- **Batch reactive updates** via synchronous multi-property writes
- **Timer-driven reactivity** with `setInterval` and reactive state
- **Dynamic CSS class binding** computed from state in templates
- A clean line between **server work** and **client work**

## File structure

- `index.html` - the page shell
- `app.js` - the Arrow-JS enhancement layer
- `server.py` - tiny local HTTP server returning HTML fragments
- `fragments/search.html` - static search fragment (also served dynamically by server)
- `fragments/results.html` - static results fragment (also served dynamically by server)
- `fragments/picker.html` - static dual-list picker fragment (also served dynamically by server)
- `fragments/notifications.html` - static notifications fragment (also served dynamically by server)
- `README.md` - how to run and how to think about the code

## How to run

From this folder:

```bash
python server.py
```

Then open:

```text
http://127.0.0.1:8000
```

## Why use a tiny HTTP server?

htmx is designed to make **real HTTP requests** and swap the returned HTML into the page. That is the point of the library.

For that reason, a small server is the easiest way to make the demo feel real without spinning up ASP.NET Core.

## How this maps to ASP.NET Core Razor Pages

You can think of the demo like this:

- `index.html` ≈ `Index.cshtml`
- `/fragments/search.html` ≈ a Razor Page handler or controller action returning a partial
- `/fragments/results.html` ≈ another partial-returning endpoint
- `/fragments/picker.html` ≈ another partial-returning endpoint
- `app.js` ≈ your progressive enhancement script loaded by the page shell

In a real app, Razor still owns:

- routing
- auth
- data loading
- form posts
- server validation
- initial HTML

htmx owns:

- asking the server for updated HTML
- swapping that HTML into the page

Arrow-JS owns:

- local state inside the swapped region
- local computed values
- local watchers
- rich UI templates and rendering

## Suggested explanation when demoing this

> "We keep the app server-rendered first. htmx is the transport and swap layer for HTML fragments. Arrow-JS enhances those fragments with rich local state, computed values and dynamic templates. That gives us modern interaction without forcing the whole page into a SPA or leaving us with brittle jQuery DOM code."

## Notes about the code

### 1. htmx and Arrow are doing different jobs

That is the main architectural point.

Avoid letting both libraries own the same concern.

Good split:

- htmx = HTTP + swap
- Arrow = local state + local rendering

### 2. Re-initialisation after swaps matters

When htmx replaces part of the DOM, any old client-side behaviour attached to that old DOM is gone.

That is why `app.js` listens for `htmx:afterSwap` and then calls `initArrowIslands(...)` on the new target.

### 3. Computed values are kept close to the state they depend on

Each island builds reactive computed values near the state object, which makes the file easier to read than scattering logic across multiple event handlers.

### 4. Watchers are for side effects, not main rendering

The templates render the UI.

The watchers record logs or activity trails.

That keeps responsibilities clearer.

### 5. nextTick() for post-render DOM work

`nextTick()` runs a callback after Arrow has finished updating the DOM.

This is useful when you need to:
- focus an input that was just rendered
- scroll to a newly added element
- measure a DOM node's dimensions
- log that a render cycle is confirmed complete

The notifications island demonstrates this by auto-focusing the message
input after each new notification is added.

### 6. Batch updates via synchronous writes

When you need to change multiple reactive properties at once, Arrow-JS
automatically batches synchronous writes into a single reactive cycle.

Setting multiple properties in the same synchronous code block avoids:
- unnecessary intermediate re-renders
- watcher callbacks firing for partially-updated state

The picker island demonstrates this with its "Reset to defaults" button,
which updates five properties in one function call.

### 7. Timer-driven reactivity

Arrow's reactivity system works with any kind of state change — not just user events.

The notifications island uses `setInterval` to decrement TTL counters every second.
When a counter reaches zero, the notification is automatically dismissed.
The reactive system picks up the change and re-renders the UI.

### 8. Dynamic CSS class binding

Arrow templates support reactive expressions inside `class` attributes.

The notifications island computes CSS class names from state
(e.g. `flash success`, `flash warning`, `flash danger`, `flash info`)
without any manual `classList` manipulation.

## Where to go next

A natural next step would be to turn this into a real Razor Pages sample with:

- `Index.cshtml`
- `_SearchPartial.cshtml`
- `_ResultsPartial.cshtml`
- `_PickerPartial.cshtml`
- a small `site.js` or page-specific module that contains the Arrow initialisers



## Latest repair

This version removes `onCleanup()` calls that were outside an Arrow `component()` context.
That misuse could stop enhancement after a fragment swap, leaving only the static fragment shell visible.
