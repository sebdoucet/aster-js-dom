# DOM Events (`dom.on`, `dom.EventBag`, `dom.each`)

`@aster-js/dom` provides three complementary primitives for working with `EventTarget` listeners using Aster.js's `IDisposable` and async-iteration patterns:

- `dom.on` — Single event listener wrapped in an idempotent `IDisposable`.
- `dom.EventBag` — `DisposableHost` container managing multiple listeners on a single `EventTarget`.
- `dom.each` — Burst-buffered `AsyncIterableIterator<T>` for consuming events with `for await...of`.

---

## Disposable Event Listeners (`dom.on`)

`dom.on` calls `target.addEventListener(type, callback, options)` immediately and returns an idempotent `IDisposable` (created via `IDisposable.create` from `@aster-js/core`) that calls `target.removeEventListener(type, callback, options)` once on disposal.

```ts
import { IDisposable } from "@aster-js/core";
import { dom } from "@aster-js/dom";

const btn = document.getElementById("save-btn");
if (btn) {
    const subscription = dom.on<MouseEvent>(btn, "click", evt => {
        evt.preventDefault();
        console.info("Saved!");
    });

    // Safe and idempotent teardown
    IDisposable.safeDispose(subscription);
}
```

### TypeScript `using` & `DisposableHost` Integration

Because `dom.on` returns a `Symbol.dispose`-compatible `IDisposable`, it works directly with `using` blocks and `DisposableHost.registerForDispose(...)`:

```ts
import { DisposableHost } from "@aster-js/core";
import { dom } from "@aster-js/dom";

class EscapeShortcut extends DisposableHost {
    constructor(onEscape: () => void) {
        super();
        this.registerForDispose(
            dom.on<KeyboardEvent>(window, "keydown", evt => {
                if (evt.key === "Escape") onEscape();
            })
        );
    }
}

using _shortcut = new EscapeShortcut(() => console.info("Closed"));
```

### Typing Events & Options

- The `type` parameter is `string`, so custom event names work without casting. Provide the generic type argument `<T extends Event>` (such as `<MouseEvent>` or `<CustomEvent<Payload>>`) to narrow the callback parameter.
- `options` accepts `AddEventListenerOptions | boolean` (for example `{ capture: true }`, `{ passive: true }`, or `{ once: true }`). The exact same `options` value is forwarded to `removeEventListener` on disposal so capture-phase listeners detach properly.
- `EventListenerObject` instances (`{ handleEvent(evt: Event): void }`) are also supported.

```ts
import { dom } from "@aster-js/dom";

const scrollSub = dom.on(window, "scroll", () => {
    // Passive scroll handler
}, { passive: true });
```

---

## Grouped Listener Management (`dom.EventBag`)

`dom.EventBag` extends `DisposableHost` from `@aster-js/core` to manage multiple event listeners attached to a single `EventTarget`.

```ts
import { IDisposable } from "@aster-js/core";
import { dom } from "@aster-js/dom";

const surface = document.getElementById("canvas")!;

const events = new dom.EventBag(surface)
    .add<PointerEvent>("pointerdown", evt => console.info("down", evt.pointerId))
    .add<PointerEvent>("pointerup", evt => console.info("up", evt.pointerId))
    .add("contextmenu", evt => evt.preventDefault());

console.info(events.size); // 3

// Remove all listeners while keeping the bag reusable:
events.clear();
console.info(events.size);     // 0
console.info(events.disposed); // false

// Re-attach later and dispose permanently:
events.add<MouseEvent>("click", evt => console.info("clicked", evt.button));
IDisposable.safeDispose(events);
console.info(events.size);     // 0
console.info(events.disposed); // true
```

### `EventBag` Lifecycle Rules

- **One target per bag**: To coordinate listeners across multiple targets (e.g., an element plus `window`), create one `EventBag` per target and register them on a `DisposableHost` via `this.registerForDispose(elEvents, windowEvents)`.
- **Reusable `clear()`**: `clear()` disposes and removes all tracked listeners and resets `size` to `0`, without marking the bag as `disposed`.
- **Do not call `add()` after disposal**: `EventBag.prototype.add` does not invoke `checkIfDisposed()`. Adding listeners to an already-disposed `EventBag` attaches them to the target, and because `DisposableHost[Symbol.dispose]()` is idempotent, disposing the bag again will not remove them.
- **No individual removal or deduplication**: `size` reflects the number of `add()` calls since construction or the last `clear()` (including listeners registered with `{ once: true }` that have already fired).

---

## Async Event Streams (`dom.each`)

`dom.each` exposes an `EventTarget` event stream as an `AsyncIterableIterator<T>`, allowing you to consume events sequentially with `for await...of` or pipe them into async-iterable utilities.

```ts
import { dom } from "@aster-js/dom";

async function readNextFourMessages(el: EventTarget): Promise<number[]> {
    const received: number[] = [];

    for await (const { detail } of dom.each<CustomEvent<number>>(el, "message")) {
        received.push(detail);
        if (received.length >= 4) break;
    }

    return received;
}
```

### How Buffering & Cleanup Work

1. **Lazy subscription**: Because `dom.each` is an `async function*`, `addEventListener` is only called when iteration begins (first `.next()` call or entering `for await`).
2. **Lossless burst buffering**: Internally, `dom.each` combines a `Deferred<T>` (from `@aster-js/async`) with a FIFO array buffer. When multiple events are dispatched synchronously in the same turn (or while the consumer is awaiting), the first resolves the `Deferred` and the rest are queued in order so no events are dropped.
3. **Automatic teardown**: Exiting the `for await` loop via `break`, `return`, or an exception (or calling `await iterator.return()`) executes the generator's `finally` block and removes the listener with the same `options`.

### Important Caveats for `dom.each`

- **Synchronous event control does not work**: Events are yielded asynchronously after synchronous DOM dispatch finishes. Calling `evt.preventDefault()` or `evt.stopPropagation()` inside the `for await` body has no effect, and `evt.currentTarget` is `null` per the DOM spec. Use `dom.on` or `dom.EventBag` when you need synchronous interception.
- **Streams never end automatically**: `dom.each` loops indefinitely until the consumer exits the loop or calls `iterator.return()`. Passing `{ signal }` or `{ once: true }` in `options` detaches the DOM listener after abort / first fire, **but does not complete the iterator** — a waiting `for await` will hang forever unless you break out of it.
- **Backpressure on high-frequency events**: Events arriving faster than the loop body processes them accumulate in memory until consumed or the loop exits. Avoid slow async work inside a `dom.each` loop bound to high-frequency events like `pointermove` or `scroll`.
- **Do not abandon started iterators**: If you drive `dom.each(...)` manually with `.next()`, always call `await iterator.return()` when done so the listener is removed.

---

## Reference

- `dom.on<T extends Event>(target: EventTarget, type: string, callback: (evt: T) => void, options?: AddEventListenerOptions | boolean): IDisposable`
- `dom.on(target: EventTarget, type: string, callback: EventListenerOrEventListenerObject, options?: AddEventListenerOptions | boolean): IDisposable`
- `dom.each<T extends Event>(target: EventTarget, type: string, options?: AddEventListenerOptions | boolean): AsyncIterableIterator<T>`
- `class dom.EventBag extends DisposableHost`:
  - `constructor(target: EventTarget)`
  - `readonly size: number`
  - `add<T extends Event>(type: string, callback: (evt: T) => void, options?: AddEventListenerOptions | boolean): this`
  - `add(type: string, callback: EventListenerOrEventListenerObject, options?: AddEventListenerOptions | boolean): this`
  - `clear(): void`
  - `protected dispose(): void`
  - Inherited from `DisposableHost`: `disposed`, `registerForDispose(...)`, `checkIfDisposed()`, `[Symbol.dispose]()`
