# Frontend Model

The classic Crescent-JS frontend is a declarative tree rendered with direct DOM
calls:

```text
RocketPage -> RocketObject -> BaseLayer subclass
```

There is no virtual DOM and no reactive state. Calling `render()` creates DOM
nodes; mutating a node with `set_property()` updates its inline styles.

---

## 1. Coordinates

Every page and every object defines its own cartesian plane.

| Concept | Formula |
|---------|---------|
| Plane width | `config.size.width` (default page 1200, object 300) |
| Plane height | `config.size.height` (default page 800, object 400) |
| X range | `-width / 2` to `+width / 2` |
| Y range | `-height / 2` to `+height / 2` (positive is up) |
| CSS left | `width / 2 + x` |
| CSS top | `height / 2 - y` |

Both `page.js` and `object.js` implement `get_cartesian_range()` and
`_cartesian_to_pixel(x, y)` independently. The formulas must stay identical.

The origin `(0, 0)` is the centre of the parent. A child is centred on its own
position with `transform: translate(-50%, -50%)`.

---

## 2. RocketPage

File: `code/src/phase1/frontend/page.js`

### Constructor fields

| Field | Default | Meaning |
|-------|---------|---------|
| `page_id` | required | registry key |
| `page_enabled` | `true` | when false the page renders hidden |
| `size` | `{ height: 800, width: 1200 }` | design plane |
| `page_bg` | `'255,255,255'` | colour string or a layer instance |
| `page_url` | `'/'` | pushed into browser history |
| `page_title` | `''` | written to `document.title` |
| `page_description` | `''` | metadata only |
| `page_type` | `'home'` | metadata only |
| `objects` | `new Map()` | `object_id -> RocketObject` |
| `index` | `new Map()` | `object_id -> z-index` |
| `position` | `new Map()` | `object_id -> {x, y}` |
| `scaling_ratios` | `new Map()` | `object_id -> ratios` (stored, not used by scaling) |
| `_originalSize` | copy of `size` | scaling reference |

The constructor can also hydrate from `objects_config`, `index_config`,
`position_config`, and `scaling_config` plain objects. This is how a page can be
rebuilt from a bundle or payload.

### Methods

| Method | Behavior |
|--------|----------|
| `get_cartesian_range()` | `{ x: {min,max}, y: {min,max} }` |
| `add_object(object)` | stores object, assigns default index and position, renders immediately if the page is already in the DOM |
| `remove_object(id)` | removes from maps and DOM |
| `get_object(id)` | object or `null` |
| `set_object_position(id, x, y)` | updates map and DOM left/top |
| `set_object_index(id, idx)` | updates map and DOM z-index |
| `set_scaling_ratio(id, h, w)` | stores ratios; **not consumed by `_apply_scaling`** |
| `render()` | builds the page DOM |
| `navigate_to(page_id)` | asks the renderer to navigate |
| `get_values()` | `{ object_id: object.get_value() }` for all objects |
| `get_element()` | current DOM node or `null` |
| `set_property(name, value)` | updates a field and the matching style |
| `destroy()` | disconnects the resize observer |

### Rendering

`render()`:

1. Creates a `div` with `data-page-id`.
2. If disabled, sets `display: none` and returns.
3. Sets width/height to the design size, `position: relative`,
   `overflow: hidden`.
4. Applies `page_bg`:
   - string -> parsed colour,
   - layer-like object with `render()` -> full-size absolute background at
     `z-index: -1`.
5. Sorts objects by index ascending.
6. Calls `_render_object()` for each and appends.
7. Marks `_needsObserverSetup = true`.

`_render_object()` overrides the object element's inline position:

```js
el.style.position = 'absolute';
el.style.left = `${centerX + x}px`;
el.style.top  = `${centerY - y}px`;
el.style.transform = 'translate(-50%, -50%)';
el.style.zIndex = index;
```

### Scaling

`_apply_scaling()` is the only scaling implementation that actually runs.

```js
const scaleX = container.clientWidth  / designWidth;
const scaleY = container.clientHeight / designHeight;
const scale  = Math.min(scaleX, scaleY);

pageElement.style.transform = `scale(${scale})`;
pageElement.style.transformOrigin = 'top left';

container.style.width  = `${designWidth  * scale}px`;
container.style.height = `${designHeight * scale}px`;
container.style.margin = '0 auto';
```

Properties:

- uniform scale, aspect ratio preserved,
- anchored at the top-left of the page element,
- container is resized to the scaled bounds and centred horizontally,
- if the container has no measurable height, the scale can collapse to 0.

`Responsive` (`responsive.js`) implements a second, ratio-based model with
`calculate_ratios()` and `scale_object()`, but **no page or renderer calls
those methods**. See the gap note at the end.

---

## 3. RocketObject

File: `code/src/phase1/frontend/object.js`

### Constructor fields

| Field | Default | Meaning |
|-------|---------|---------|
| `object_id` | required | registry key |
| `object_enabled` | `true` | hidden when false |
| `size` | `{ height: 400, width: 300 }` | local plane |
| `layers` | `new Map()` | `layer_id -> layer` |
| `index` | `new Map()` | `layer_id -> z-index` |
| `position` | `new Map()` | `layer_id -> {x, y}` |
| `bg_layer` | `config.bg_layer` | layer id that fills the object |
| `page_position` | `{x:0,y:0}` | convenience copy, used by the cache |
| `page_index` | `0` | convenience copy, used by the cache |
| `modified_at` | `Date.now()` | cache freshness |
| `_transition` | `null` | attached transition |

It can hydrate from `layers_config`, `index_config`, and `position_config`.

### Methods

| Method | Behavior |
|--------|----------|
| `get_cartesian_range()` | local range |
| `add_layer(layer)` | stores layer with default index/position, renders if mounted |
| `remove_layer(id)` | removes and clears `bg_layer` if it matched |
| `get_layer(id)` | layer or `null` |
| `set_layer_index(id, idx)` | updates z-index |
| `set_layer_position(id, x, y)` | updates left/top and transform |
| `set_bg_layer(id)` | marks a background layer and re-renders |
| `render()` | builds the object DOM |
| `get_value()` | `{ input_layer_id: value }` for input layers only |
| `set_property(name, value)` | updates a field, stamps `modified_at`, updates styles |
| `set_transition(t)` | stores a transition reference |

### Rendering and clipping

`render()`:

1. Creates a `div` with `data-object-id`.
2. If disabled, hides it.
3. Sets width/height to `size`, `position: absolute`, `overflow: hidden`.
4. Sorts layers by index ascending.
5. Calls `_render_layer()` for each.

`overflow: hidden` is the clipping rule from the specification: anything outside
the object bounds is cut off.

`_render_layer()` overrides the layer's own inline positioning:

```js
layer.position = pos;
layer.index = idx;

el.style.position = 'absolute';
el.style.left = `${centerX + x}px`;
el.style.top  = `${centerY - y}px`;
el.style.transform = `translate(-50%, -50%) rotate(${rotate})`;
el.style.zIndex = idx;
```

If the layer is the object's `bg_layer`, it is forced to fill the object:

```js
el.style.left = '0';
el.style.top = '0';
el.style.width = '100%';
el.style.height = '100%';
el.style.transform = 'none';
el.style.zIndex = -1;
```

---

## 4. Layers

File prefix: `code/src/phase1/frontend/`

All layers extend `BaseLayer`, which owns:

| Field | Default |
|-------|---------|
| `layer_id` | required |
| `layer_type` | `'base'` |
| `layer_enabled` | `true` |
| `colour` | `'0,0,0'` |
| `opacity` | `'100%'` |
| `rounded_corners` | `'0px'` |
| `rotate` | `'0deg'` |
| `size` | `{ height: 50, width: 50 }` |
| `position` | `{ x: 0, y: 0 }` |
| `index` | `0` |

`BaseLayer.render()` creates a generic coloured `div`. `BaseLayer` parses:

- colour `"r,g,b"` or `"r,g,b,a"` -> `rgb()` / `rgba()`,
- opacity `"100%"` -> `1`,
- rotation `"360"` -> `"360deg"`,
- rounded corners with flexible spacing, for example `"8 px 4 px"`.

Each subclass overrides `render()` and often `_applyPropertyToElement()`.

### TextLayer

File: `text_layer.js`

Fields:

| Field | Meaning |
|-------|---------|
| `text` | string content |
| `size` | font size in pixels (note: not a `{width,height}` object) |
| `spacing` | letter spacing, number or `{ internal, external }` |
| `font` | font family |
| `strike`, `underline`, `highlight`, `bold` | boolean styles |
| `properties` | per-substring overrides |

Per-character overrides use the specification's quoted range syntax:

```text
property(abc'de'fxx) = { colour = 255,0,0, bold = true }
```

`_buildOverrideMap()` maps character indexes to style objects. `render()` emits
one `span` per character or per styled run, so a substring can have its own
colour, size, spacing, font, decoration, highlight, and weight. The base text
style comes from `_getDefaultStyle()`.

### ImageLayer

File: `image_layer.js`

Fields: `image_location` (local path or URL), plus inherited size, colour,
opacity, corners, rotation.

`render()` creates a container with an `<img>` that fills it (`width/height:
100%`, `object-fit: cover`). The image is clipped by the layer's
`overflow: hidden` and border radius. When `colour` is set and is not the
default `0,0,0`, a full-size overlay is added with `mix-blend-mode: multiply`.

### ShapeLayer

File: `shape_layer.js`

Field: `layer_vertices` (default `4`).

- `3` -> triangle
- `4` -> rectangle
- `5+` -> regular polygon
- `0` or `'circle'` -> circle / ellipse

`render()` uses an inline SVG for polygons and a styled `div` for rectangles and
circles. `_calculatePolygonPoints()` computes the vertices around the centre.

### InputLayer

File: `input_layer.js`

Fields:

| Field | Meaning |
|-------|---------|
| `input_method` | `'text box'` or `'list'` |
| `box_length` | text input `size` attribute |
| `box_inner_text` | placeholder |
| `box_inner_text_properties` | `underline`, `strike`, `bold`, `italic` |
| `box_inner_text_font` | placeholder font |
| `colour_text` | placeholder colour |
| `written_inner_text_properties` | written text decorations |
| `written_inner_text_font` | written font |
| `colour_text_written` | written colour |
| `select` | `'one'`, `'more_than_one'`, or `{ min, max }` |
| `list_elements` | option strings |

`get_value()` returns:

- text box -> the input's current string, or `null` if not rendered,
- list -> an array of checked values.

Input values reach backend code through `object.get_value()` and
`page.get_values()`, or through `Collect` with an input layer as a source.

### FrameworkLayer

File: `framework_layer.js`

Extends `BaseLayer` and embeds a React or Angular component inside a layer box.

- `layer_id` is `react`, `angular`, or `<framework>:<name>`.
- `code` may be a source string, a component function, or
  `{ component, props }`.
- Component-form code mounts for real (React via `ReactDOM.createRoot`, Angular
  via `createComponent`).
- String source is **not evaluated**. It renders as an inert preview unless the
  config supplies a `compile` hook.
- `assert_fits()` throws when content exceeds the box.
- `check_overflow()` reports overflow to the console and can render a badge.
- `react`, `react-dom`, and `@angular/core` are optional dev dependencies; the
  layer works without them, but live mounting needs them.

See [05-js-first.md](05-js-first.md) for the JS-First alternative and
`docs/framework-layers.md` for the user-facing guide.

---

## 5. Renderer

File: `renderer.js`

### Fields

| Field | Default |
|-------|---------|
| `pages` | `Map<page_id, RocketPage>` |
| `_container` | `null` |
| `_currentPage` | `null` |
| `_baseHTML` | `null` |
| `_rootSelector` | `'#crescent-root'` |

### Methods

| Method | Behavior |
|--------|----------|
| `register_page(page)` | stores by `page.page_id` |
| `basehtml(htmlOrPath)` | sets the base HTML marker |
| `root(selector)` | sets the mount selector |
| `mount(container)` | sets a direct container |
| `navigate(page_id)` | renders and mounts a page, applies scaling, reattaches triggers, updates title and URL |
| `render_full_page(page_id)` | serializes a rendered page and injects it into base HTML |
| `get_current_page()` | current page object |
| `get_page(page_id)` | page or `null` |

`navigate()` does not clear the registry or destroy the previous page's observer.
Navigating back to the same page rebuilds its DOM and installs a new observer;
the old observer reference is overwritten on the page object.

---

## 6. Transition

File: `transition.js`

A transition animates property changes on objects and layers.

```js
const t = crescent.transition({
  objects: [obj],
  time: '2s',                 // or 2000 (ms)
  changes: [
    { object_id: 'hero', layer_id: 'title', property: 'size.width', value: 200 },
    { object_id: 'hero', layer_id: 'bg', property: 'colour', value: '255,0,0' }
  ]
});
t.play();
```

Methods:

| Method | Behavior |
|--------|----------|
| `play(onComplete)` | stores original values, animates forward |
| `reverse(onComplete)` | animates back to the stored values |
| `stop()` | cancels the animation frame |
| `is_playing()` | boolean |
| `add_change(object_id, layer_id, property, value)` | appends a change |
| `add_object(object)` | adds an object to the lookup list |

Internals:

- duration is parsed by `_parse_duration()`; numbers are milliseconds and
  strings with `s`/`ms` are converted,
- values are resolved with `_get_current_value()` and written with
  `_set_property_value()`,
- numeric values interpolate; colours interpolate per channel,
- `_ease_in_out(t)` is the easing curve,
- animation uses `requestAnimationFrame` when available.

`Transition` needs a browser. In Node, `requestAnimationFrame` is missing and
the animation cannot advance.

---

## 7. Trigger

File: `trigger.js`

A trigger binds one DOM event on one layer and runs a true/false sequence.

Fields:

| Field | Default |
|-------|---------|
| `layer_id` | required |
| `event` | `'click'` |
| `condition` | `null` (treated as true) |
| `true_sequence` | `[]` |
| `false_sequence` | `[]` |
| `redirect_page` | `null` |
| `hover_direction` | `null` (`'enter'` or `'leave'`) |

Supported events: `click`, `hover`, `scroll`, `keypress`, `focus`, `submit`.
`keypress` and `focus` also set `tabindex="0"`.

Methods:

| Method | Behavior |
|--------|----------|
| `attach(layer?)` | resolves the element and binds; marks pending if absent |
| `tryAttach()` | retries pending binding, rebinding if the element changed |
| `detach()` | removes listeners |
| `on_true(action)` / `on_false(action)` | append actions |
| `set_condition(fn)` / `set_redirect(id)` | setters |

Action handling in `_execute_sequence()`:

| Action | Behavior |
|--------|----------|
| function | called as `(event, layer)` |
| `{ type: 'transition', transition }` | calls `transition.play()` |
| `{ type: 'api_call', api_call }` | calls `api_call.execute()` |
| `{ type: 'redirect', page_id }` | `window.crescent._renderer.navigate(page_id)` |
| `{ type: 'redirect', url }` | strips a leading slash, navigates through `window.crescent._renderer`; falls back to `window.location.href` |
| `{ type: 'set_property', layer_id, property, value }` | looks the layer up in `window.crescent._layers` and calls `layer.set_property()` |

Unknown action types are silently ignored. There is no `collect` or
`call_function` action branch.

`Trigger` locates layers through `window.crescent._layers`. Without the global,
only a direct layer reference or a DOM `[data-layer-id]` match works.

---

## 8. Responsive

File: `responsive.js`

Breakpoints default to:

| Name | Max width |
|------|-----------|
| mobile | 480 |
| tablet | 768 |
| desktop | 1200 |
| large | Infinity |

Methods:

| Method | Behavior |
|--------|----------|
| `init(page)` | stores the page and installs a window resize listener |
| `get_breakpoint()` | current breakpoint name |
| `calculate_ratios(object, viewportWidth, viewportHeight)` | ratio pairs from object position/size |
| `scale_object(object, originalWidth, originalHeight, newWidth, newHeight)` | positions and resizes one object by ratio |
| `destroy()` | removes the listener |

Despite the file comment describing ratio-based scaling as the framework's
scaling model, the live page path uses a CSS transform instead. `Responsive` is
only active if application code creates it and calls its methods.

---

## Verified gaps

1. **Two scaling systems exist; only one runs.** `page._apply_scaling()` uses
   `Math.min(scaleX, scaleY)` and a CSS transform. `Responsive.scale_object()`
   implements per-object ratio scaling but is never called by `RocketPage`,
   `RocketRenderer`, or `rocket.js`.

2. **`Page.navigate_to()` adds a leading slash.** `renderer.navigate()` looks up
   the exact key. Pages are registered by raw `page_id`, so `navigate_to('home')`
   requests `'/home'` and fails unless the page was registered as `'/home'`.

3. **`BaseLayer.render()` and `Object._render_layer()` both write positioning.**
   The object overwrites the layer's transform, so the layer's own
   `position`/`rotate` transform is discarded when rendered inside an object. The
   object's `position` map is the effective source of truth.

4. **TextLayer's `size` is overloaded.** A number is treated as the font size;
   the container width and height become `auto`. An object is treated as the box
   size, but the same object is also written into `font-size`, producing the
   invalid value `[object Object]`. A text layer cannot express both a font size
   and a box size through this one field.

5. **`Object.set_transition()` does not register the transition.** Only
   `crescent.transition()` adds it to `_transitions`.

6. **InputLayer's `select: { min, max }` does not enforce min/max.** It only
   switches the widget to checkboxes. No validation exists on read or collect.
