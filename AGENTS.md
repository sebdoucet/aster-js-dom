# `@aster-js/dom` — AI Agent Reference

> Stand-alone, exhaustive technical reference for AI coding agents consuming, extending, or maintaining `@aster-js/dom` (v1.1.0).

## 1. Overview & Export Surface

`@aster-js/dom` is a lightweight browser DOM utility package built on `@aster-js/core` (`IDisposable`, `DisposableHost`) and `@aster-js/async` (`Deferred`), with `tslib` as its only other runtime dependency.

`package.json` defines a **single** package export (`"."`). `src/index.ts` exports **only** the `dom` namespace (`export * as dom from "./utilities";`):

| Source Module | Exported Symbols (via `import { dom } from "@aster-js/dom"`) |
| :--- | :--- |
| `src/utilities/events.ts` | `dom.on`, `dom.each` |
| `src/utilities/event-bag.ts` | `dom.EventBag` |
| `src/utilities/position.ts` | `dom.isVisible`, `dom.inBounds` |

> **Important import & naming notes**:
> - There is **no** subpath export (do **not** import from `@aster-js/dom/utilities`).
> - There are **no** top-level named exports (`on`, `each`, `EventBag`, `isVisible`, `inBounds` are all properties on `dom`).
> - There is **no** `dom.once` helper (use `dom.on(target, type, cb, { once: true })` or break after one iteration of `dom.each`).
> - There is **no** `isOver` or `isInBounds` function; the bounds check is named `dom.inBounds`.

---

## 2. DOM Event Helpers (`src/utilities/events.ts`)

### 2.1 Exact Public API Signatures

```ts
// Accessed via `dom.on` and `dom.each`
export function on<T extends Event>(
    target: EventTarget,
    type: string,
    callback: (evt: T) => void,
    options?: AddEventListenerOptions | boolean
): IDisposable;
export function on(
    target: EventTarget,
    type: string,
    callback: EventListenerOrEventListenerObject,
    options?: AddEventListenerOptions | boolean
): IDisposable;

export async function* each<T extends Event>(
    target: EventTarget,
    type: string,
    options?: AddEventListenerOptions | boolean
): AsyncIterableIterator<T>;
```

### 2.2 `dom.on` Semantics & Invariants

- **Immediate subscription**: Calls `target.addEventListener(type, callback, options)` synchronously when invoked.
- **Idempotent disposal**: Wraps teardown in `IDisposable.create(() => target.removeEventListener(type, callback, options))` from `@aster-js/core`. Calling `[Symbol.dispose]()` or `IDisposable.safeDispose(handle)` multiple times executes `removeEventListener` at most once.
- **Exact `options` forwarding**: The exact `options` argument passed to `addEventListener` is forwarded to `removeEventListener`, preserving DOM `capture` flag matching.
- **Generic event typing**: Because `type` is typed as `string` (not `keyof HTMLElementEventMap`), custom event names work without type assertions. TypeScript does **not** infer `T` from `type` — supply the type parameter explicitly (`dom.on<MouseEvent>(...)`, `dom.on<CustomEvent<MyDetail>>(...)`) when you need a narrowed event object.
- **Any `EventTarget`**: Works with `Window`, `Document`, `HTMLElement`, `SVGElement`, `AbortSignal`, `MessagePort`, `EventSource`, or custom `EventTarget` subclasses.
- **`EventListenerObject` support**: The second overload accepts objects implementing `{ handleEvent(evt: Event): void }`.

### 2.3 `dom.each` Buffering, Lifecycle & Invariants

- **Lazy attachment (async generator)**: Calling `dom.each(target, type, options)` creates a suspended `AsyncIterableIterator<T>`. `target.addEventListener(...)` is **not** called until iteration begins (first `.next()` call or entering `for await`).
- **Burst buffering (`Deferred<T>` + FIFO queue)**:
  - Uses a reusable `Deferred<T>` from `@aster-js/async` and an internal `buffer: T[]`.
  - When an event fires while `!deferred.completed`, it resolves `deferred`.
  - Any subsequent events dispatched synchronously (or before the generator resumes past `yield await deferred` and calls `deferred.reset()`) observe `deferred.completed === true` and are appended to `buffer` in FIFO order.
  - On resumption, the generator calls `deferred.reset()`, splices all buffered events (`const pending = buffer.splice(0)`), and yields them via `yield* pending` before awaiting `deferred` again.
  - If new events fire *while* `yield* pending` is yielding to a slow consumer, `deferred` is already reset to idle: the first new event resolves `deferred` and subsequent ones queue into `buffer`, so they are yielded on the next loop pass without loss.
- **Automatic teardown via `try / finally`**:
  - Exiting a `for await` loop via `break`, `return`, or throwing an error (or explicitly calling `await iterator.return()`) runs the `finally` block and calls `target.removeEventListener(type, listener, options)`.
- **Infinite stream**: The loop is `while (true)` and never terminates on its own.
  - Passing `{ signal }` in `options` detaches the DOM listener upon abort, **but does NOT resolve or reject the pending `await deferred`** — a waiting `for await` loop will hang forever unless terminated externally.
  - Passing `{ once: true }` yields the first event and then hangs forever awaiting a second event unless the consumer breaks out of the loop.
- **Post-dispatch async delivery**: Events are yielded in a subsequent microtask after synchronous DOM dispatch finishes:
  - Calling `evt.preventDefault()` or `evt.stopPropagation()` inside a `for await` loop body has **no effect**.
  - `evt.currentTarget` is `null` per the DOM specification (use `evt.target` or your own target reference).
- **Unbounded buffer**: Under high-frequency events (`mousemove`, `scroll`, `pointermove`) with a slow async loop body, `buffer` grows without bound until drained or the loop exits.

---

## 3. Managed Listener Collections (`src/utilities/event-bag.ts`)

### 3.1 Exact Public API Signatures

```ts
// Accessed via `dom.EventBag`
export class EventBag extends DisposableHost {
    /** Number of listener handles currently tracked in this bag. */
    get size(): number;

    constructor(target: EventTarget);

    /** Attach a listener to the bag's target via dom.on() and return `this` for chaining. */
    add<T extends Event>(
        type: string,
        callback: (evt: T) => void,
        options?: AddEventListenerOptions | boolean
    ): this;
    add(
        type: string,
        callback: EventListenerOrEventListenerObject,
        options?: AddEventListenerOptions | boolean
    ): this;

    /** Safe-dispose and remove all tracked listeners, resetting size to 0 without disposing the bag. */
    clear(): void;

    /** DisposableHost teardown hook — delegates to clear(). */
    protected dispose(): void;

    // Inherited from DisposableHost (@aster-js/core):
    // get disposed(): boolean;
    // registerForDispose(...disposableOrAction: (IDisposable | Func)[]): void;
    // protected checkIfDisposed(): void;
    // [Symbol.dispose](): void;
}
```

### 3.2 Lifecycle Rules & Edge Cases

- **Single target**: Each `EventBag` is permanently bound to the `EventTarget` passed to its constructor. To manage listeners across multiple targets, create one `EventBag` per target and register them on a parent `DisposableHost` (or register one bag on another via `registerForDispose`).
- **Fluent API**: `add(...)` returns `this`, allowing chained setup (`new dom.EventBag(el).add(...).add(...)`).
- **`clear()` vs `[Symbol.dispose]()`**:
  - `clear()` calls `IDisposable.safeDisposeAll(this._events.splice(0))`, detaching all listeners and resetting `size` to `0`, while leaving `disposed === false` so the bag can be reused.
  - `[Symbol.dispose]()` (from `DisposableHost`) sets `disposed = true`, disposes any items registered via `registerForDispose(...)`, and calls `protected dispose()` → `this.clear()`. Subsequent `[Symbol.dispose]()` calls are no-ops.
- **`add()` does NOT call `checkIfDisposed()`**: Calling `add(...)` on an already-disposed `EventBag` does **not** throw `DisposedError` — it still attaches the listener to `_target` and pushes its handle into `_events`. Because `DisposableHost[Symbol.dispose]()` is idempotent, disposing the bag a second time will **not** clean up listeners added after disposal (only `bag.clear()` would remove them). Never call `add()` after disposal.
- **No individual removal or deduplication**: `EventBag` has no `remove()` method and does not deduplicate registrations. `size` equals the number of `add()` calls since construction or the last `clear()` — even if a listener was registered with `{ once: true }` and has already fired.

---

## 4. Viewport & Bounds Helpers (`src/utilities/position.ts`)

### 4.1 Exact Public API Signatures

```ts
// Accessed via `dom.isVisible` and `dom.inBounds`
export function isVisible(rect: DOMRect): boolean;
export function isVisible(el: HTMLElement): boolean;

export function inBounds(el: HTMLElement, x: number, y: number): boolean;
```

### 4.2 Geometry Semantics & Edge Cases

- **`dom.isVisible(elOrRect)`**:
  - Evaluates:
    ```ts
    const rect = elOrRect instanceof HTMLElement ? elOrRect.getBoundingClientRect() : elOrRect;
    return rect.top >= 0
        && rect.left >= 0
        && rect.bottom <= document.documentElement.clientHeight
        && rect.right <= document.documentElement.clientWidth;
    ```
  - **Full viewport containment only**: Returns `true` iff **all four edges** lie inclusively within `[0, clientWidth] × [0, clientHeight]`. Partially visible elements or elements larger than the viewport return `false`.
  - **Layout viewport excludes scrollbars**: Compares against `document.documentElement.clientWidth` and `document.documentElement.clientHeight` (not `window.innerWidth` / `window.innerHeight`).
  - **Does NOT check CSS visibility or occlusion**:
    - Elements with `visibility: hidden`, `opacity: 0`, or covered by another element / clipped by `overflow: hidden` still return `true` if their rect is inside the viewport.
    - **Crucial edge case**: An element with `display: none` (or disconnected from the DOM) has a zero `DOMRect` (`{ top: 0, left: 0, bottom: 0, right: 0 }`), which satisfies all four comparisons and returns **`true`**!
  - **`HTMLElement` vs `SVGElement` / `Element`**: Uses `elOrRect instanceof HTMLElement`. Passing an `SVGElement` bypasses `getBoundingClientRect()` and treats it as a `DOMRect`, returning `false`. Pass `svgEl.getBoundingClientRect()` (a `DOMRect`) instead.
  - **No null guard**: Passing `null` or `undefined` throws a `TypeError`.

- **`dom.inBounds(el, x, y)`**:
  - Evaluates:
    ```ts
    const rect = el.getBoundingClientRect();
    return x >= rect.left
        && x <= rect.right
        && y >= rect.top
        && y <= rect.bottom;
    ```
  - **Viewport coordinates required**: `(x, y)` must be in the same coordinate space as `getBoundingClientRect()` — use `clientX` / `clientY` from `MouseEvent`, `PointerEvent`, or `Touch` (NOT `pageX`/`pageY` and NOT `offsetX`/`offsetY`).
  - **Inclusive edges**: Coordinates lying exactly on `rect.left`, `rect.right`, `rect.top`, or `rect.bottom` return `true`.
  - **Layout read per call**: Always invokes `el.getBoundingClientRect()` (there is no `DOMRect` overload). Does not guard against `null`/`undefined`.

---

## 5. Common Pitfalls & Anti-Patterns

1. **Do NOT import from `@aster-js/dom/utilities` or import named exports at the top level**: `package.json` only exports `"."`, and `src/index.ts` only exports `dom`. Always use `import { dom } from "@aster-js/dom"`.
2. **Do NOT call non-existent names `dom.isOver`, `dom.isInBounds`, or `dom.once`**: Use `dom.inBounds(el, x, y)` for hit-testing and `dom.on(target, type, cb, { once: true })` for one-shot listeners.
3. **Do NOT call `evt.preventDefault()` or `evt.stopPropagation()` inside `for await (const evt of dom.each(...))`**: `dom.each` yields asynchronously after synchronous DOM dispatch has finished, so dispatch-control methods have no effect and `evt.currentTarget` is `null`. Use `dom.on` or `dom.EventBag` when synchronous event interception is required.
4. **Do NOT rely on `{ signal }` or `{ once: true }` to terminate a `dom.each` loop**: Neither resolves/completes the internal `Deferred`; the `for await` loop will wait indefinitely after the last event. Always exit with `break` / `return` (or manually race/call `iterator.return()`).
5. **Do NOT abandon a started `dom.each` iterator without closing it**: Once `.next()` has been called, the listener stays attached until the loop exits or `await iterator.return()` is called.
6. **Do NOT call `eventBag.add(...)` after `eventBag` has been disposed**: `add()` does not call `checkIfDisposed()`, so post-disposal listeners attach to the target and will not be removed by a second `[Symbol.dispose]()` call.
7. **Do NOT use `dom.isVisible(el)` to detect `display: none`, `visibility: hidden`, `opacity: 0`, or partial viewport intersection**: `display: none` produces a `0×0` rect at `(0, 0)`, for which `dom.isVisible(el)` returns `true`. Check `rect.width > 0 && rect.height > 0` (or `getComputedStyle`) when CSS visibility matters, or use `IntersectionObserver` for partial visibility.
8. **Do NOT pass an `SVGElement` directly to `dom.isVisible(svgEl)`**: `isVisible` checks `instanceof HTMLElement`; pass `dom.isVisible(svgEl.getBoundingClientRect())` instead.
9. **Do NOT pass `evt.pageX` / `evt.pageY` to `dom.inBounds(el, x, y)`**: `inBounds` compares against `getBoundingClientRect()` (viewport coordinates). Always pass `evt.clientX` and `evt.clientY`.
10. **Do NOT pass nullable `document.getElementById(...)` results directly to `dom.isVisible` or `dom.inBounds`**: Neither function checks for `null`; narrow the element first.

---

## 6. Commands & Detailed Guides

```bash
npm run build   # Compile TypeScript -> lib/esm/ and lib/cjs/
npm test        # Compile tests, bundle via Rollup, run Karma/ChromeHeadless
npm run debug   # Run Karma in debug mode (karma.debug.js)
```

For deep-dive guides with full examples, see:
- [`doc/events.md`](./doc/events.md)
- [`doc/position.md`](./doc/position.md)
