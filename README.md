# `@aster-js/dom`

Lightweight DOM utilities for the Aster.js ecosystem — `IDisposable`-based event listeners, fluent `EventBag` lifecycle management, lossless async-iterable event streams, and viewport/bounds geometry helpers.

## Installation

```bash
npm install @aster-js/dom
```

## Key Features

- **Disposable Event Listeners (`dom.on`)**: Wrap `EventTarget.addEventListener` in an idempotent `IDisposable` handle compatible with TypeScript `using` blocks, `IDisposable.safeDispose()`, and `DisposableHost.registerForDispose()`.
- **Managed Event Bags (`dom.EventBag`)**: Fluent `DisposableHost` subclass bound to an `EventTarget` for registering, counting (`size`), resetting (`clear()`), and tearing down groups of listeners together.
- **Async-Iterable Event Streams (`dom.each`)**: Consume DOM events with `for await...of`, backed by `@aster-js/async`'s `Deferred` with burst buffering and automatic `removeEventListener` cleanup on loop exit.
- **Viewport & Bounds Helpers (`dom.isVisible`, `dom.inBounds`)**: Check whether an `HTMLElement` or `DOMRect` is fully contained within the layout viewport, or test whether viewport coordinates `(x, y)` fall within an element's bounding box.

## Quick Start

### Disposable Event Listeners (`dom.on`)

```ts
import { IDisposable } from "@aster-js/core";
import { dom } from "@aster-js/dom";

const button = document.getElementById("submit-btn");
if (button) {
    const clickSub = dom.on<MouseEvent>(button, "click", evt => {
        console.info("Clicked at", evt.clientX, evt.clientY);
    });

    // Later — safe and idempotent:
    IDisposable.safeDispose(clickSub);
}
```

Or manage teardown automatically with TypeScript `using`:

```ts
import { dom } from "@aster-js/dom";

function listenBriefly(target: EventTarget): void {
    using _sub = dom.on(target, "resize", () => console.info("Resized"));
    // Listener is automatically removed when `_sub` leaves scope
}
```

### Grouped Component Listeners (`dom.EventBag`)

```ts
import { DisposableHost } from "@aster-js/core";
import { dom } from "@aster-js/dom";

class PanelController extends DisposableHost {
    private readonly _events: dom.EventBag;

    constructor(panel: HTMLElement) {
        super();
        this._events = new dom.EventBag(panel)
            .add<PointerEvent>("pointerdown", evt => this.onPointerDown(evt))
            .add<KeyboardEvent>("keydown", evt => this.onKeyDown(evt));

        this.registerForDispose(this._events);
    }

    private onPointerDown(evt: PointerEvent): void { /* ... */ }
    private onKeyDown(evt: KeyboardEvent): void { /* ... */ }
}
```

### Async Event Streams (`dom.each`)

```ts
import { dom } from "@aster-js/dom";

async function collectThreeEvents(el: EventTarget): Promise<number[]> {
    const values: number[] = [];
    for await (const { detail } of dom.each<CustomEvent<number>>(el, "metric")) {
        values.push(detail);
        if (values.length >= 3) break; // Automatically removes the event listener
    }
    return values;
}
```

### Viewport Visibility & Hit-Testing (`dom.isVisible` & `dom.inBounds`)

```ts
import { dom } from "@aster-js/dom";

const card = document.getElementById("card");
if (card) {
    // True when all four edges are inside the current viewport
    if (dom.isVisible(card)) {
        console.info("Card is completely inside the viewport");
    }

    // True when viewport coordinates (clientX, clientY) are inside the element bounds
    dom.on<PointerEvent>(window, "pointermove", evt => {
        const hovering = dom.inBounds(card, evt.clientX, evt.clientY);
        card.dataset.hover = String(hovering);
    });
}
```

## API Overview

All exports are exposed under the single `dom` namespace from `@aster-js/dom`:

| Export | Kind | Description |
| :--- | :--- | :--- |
| `dom.on` | Function | Attaches an event listener and returns an idempotent `IDisposable` that removes it |
| `dom.each` | Async generator | Yields DOM events as an `AsyncIterableIterator<T>` with burst buffering and auto-cleanup |
| `dom.EventBag` | Class (`extends DisposableHost`) | Manages multiple listeners on one `EventTarget` with chaining, `size`, `clear()`, and disposal |
| `dom.isVisible` | Function | Checks whether an `HTMLElement` or `DOMRect` is completely contained inside the layout viewport |
| `dom.inBounds` | Function | Checks whether viewport coordinates `(x, y)` lie inclusively inside an `HTMLElement`'s bounding rect |

## AI-Ready Documentation

- **[`llms.txt`](./llms.txt)** — Concise LLM index & quick-start entry point.
- **[`AGENTS.md`](./AGENTS.md)** — Complete, self-contained AI coding-agent technical reference (every exported symbol, exact TypeScript signatures, buffering & lifecycle invariants, geometry edge cases, and common pitfalls).

## Documentation Guides

| Guide | Topics Covered |
| :--- | :--- |
| [`doc/events.md`](./doc/events.md) | `dom.on`, `dom.EventBag`, `dom.each`, typed events, `DisposableHost` / `using` integration, burst buffering, and cleanup caveats |
| [`doc/position.md`](./doc/position.md) | `dom.isVisible`, `dom.inBounds`, `HTMLElement` vs `DOMRect` inputs, viewport coordinate systems, and CSS/SVG edge cases |

## Commands

```bash
npm run build   # Compile TypeScript to ESM (lib/esm/) and CJS (lib/cjs/)
npm test        # Compile tests, bundle with Rollup, run Karma
npm run debug   # Run Karma in interactive debug mode
```
