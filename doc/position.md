# Viewport Visibility & Bounds (`dom.isVisible`, `dom.inBounds`)

`@aster-js/dom` provides two synchronous DOM geometry helpers operating in **layout viewport coordinates** (`getBoundingClientRect()`):

- `dom.isVisible(elOrRect)` — Tests whether an `HTMLElement` or `DOMRect` is completely contained within the current viewport.
- `dom.inBounds(el, x, y)` — Tests whether viewport coordinates `(x, y)` fall inclusively inside an `HTMLElement`'s bounding box.

---

## Viewport Visibility (`dom.isVisible`)

`dom.isVisible` checks that all four edges of the bounding box lie inclusively inside `[0, document.documentElement.clientWidth] × [0, document.documentElement.clientHeight]`:

```ts
import { dom } from "@aster-js/dom";

const banner = document.getElementById("promo-banner");
if (banner && dom.isVisible(banner)) {
    console.info("Banner is completely inside the viewport");
}
```

### Reusing a Precomputed `DOMRect`

When you already have a `DOMRect` from `getBoundingClientRect()`, pass it directly to avoid triggering an extra layout measurement:

```ts
import { dom } from "@aster-js/dom";

const el = document.getElementById("card");
if (el) {
    const rect = el.getBoundingClientRect();
    const fullyVisible = dom.isVisible(rect);
    console.info({ width: rect.width, height: rect.height, fullyVisible });
}
```

### `SVGElement` and Other Non-`HTMLElement` Elements

`dom.isVisible` uses `elOrRect instanceof HTMLElement` to decide whether to call `getBoundingClientRect()`. Because `SVGElement` does **not** inherit from `HTMLElement`, pass its `DOMRect` explicitly:

```ts
import { dom } from "@aster-js/dom";

const svg = document.querySelector("svg");
if (svg && dom.isVisible(svg.getBoundingClientRect())) {
    console.info("SVG is completely inside the viewport");
}
```

### Important Geometry & CSS Nuances

- **Full containment, not partial intersection**: Returns `false` if even 1px of the element extends outside the viewport, or if the element is larger than the viewport. For partial visibility or scroll-container clipping, use `IntersectionObserver`.
- **Excludes scrollbars**: Uses `document.documentElement.clientWidth` and `document.documentElement.clientHeight` rather than `window.innerWidth` / `window.innerHeight`.
- **Does not inspect CSS styles or occlusion**:
  - Elements hidden via `visibility: hidden`, `opacity: 0`, `overflow: hidden` ancestors, or covered by other elements still return `true` if their bounding rect sits inside the viewport.
  - **Watch out for `display: none` or detached elements**: `getBoundingClientRect()` returns `{ top: 0, left: 0, bottom: 0, right: 0 }`, which satisfies `top >= 0 && left >= 0 && bottom <= clientHeight && right <= clientWidth`, so `dom.isVisible` returns **`true`**. Check `rect.width > 0 && rect.height > 0` first if the element may be undisplayed or detached.

---

## Coordinate Hit-Testing (`dom.inBounds`)

`dom.inBounds(el, x, y)` measures `el.getBoundingClientRect()` and checks whether `(x, y)` falls inclusively within `[rect.left, rect.right] × [rect.top, rect.bottom]`:

```ts
import { dom } from "@aster-js/dom";

const dropZone = document.getElementById("drop-zone");
if (dropZone) {
    const sub = dom.on<PointerEvent>(window, "pointermove", evt => {
        // Always use clientX / clientY (viewport coordinates)
        const isInside = dom.inBounds(dropZone, evt.clientX, evt.clientY);
        dropZone.classList.toggle("is-target", isInside);
    });
}
```

### Coordinate System & Edge Cases

- **Use `clientX` / `clientY`**: `getBoundingClientRect()` returns viewport-relative coordinates. Passing `pageX` / `pageY` produces incorrect results whenever the document is scrolled; passing `offsetX` / `offsetY` produces incorrect results because those are element-relative.
- **Inclusive boundaries**: Points lying directly on `rect.left`, `rect.right`, `rect.top`, or `rect.bottom` return `true`.
- **Reflow per call**: `dom.inBounds` invokes `el.getBoundingClientRect()` on every call and does not have a `DOMRect` overload.
- **Non-null element required**: Narrow nullable queries (`document.getElementById`, `document.querySelector`) before calling `dom.inBounds` or `dom.isVisible`.

---

## Reference

- `dom.isVisible(rect: DOMRect): boolean`
- `dom.isVisible(el: HTMLElement): boolean`
- `dom.inBounds(el: HTMLElement, x: number, y: number): boolean`
