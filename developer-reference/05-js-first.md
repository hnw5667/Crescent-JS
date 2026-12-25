# JS-First Component System

JS-First is the second frontend path. Instead of composing pages/objects/layers
at runtime, the developer defines components in JavaScript, the framework
generates deterministic HTML at build time, and the browser hydrates that HTML.

The goal is one source of truth:

```text
crescent.component(config)
        |
        +--> JS payload  (sections, styles, ids)
        +--> HTML        (section-{name} ids, inline CSS)
        +--> cache entry (JS + HTML together)
```

---

## 1. `crescent.component(config)`

Creates a `JSComponent` and registers it in `rocket._components` by
`component_id`.

### Required

| Field | Meaning |
|-------|---------|
| `component_id` | unique id; also the registry key |

### Optional

| Field | Meaning |
|-------|---------|
| `component_name` | display name, defaults to id |
| `component_enabled` | defaults to `true` |
| `size` | `{ width, height }`; `null` means auto |
| `style` | component-level defaults |
| `className` / `class_name` | extra class |
| `modified_at` | cache freshness timestamp |
| `sections` | array or object of sections |

### Section forms

A section may be an array element:

```js
{
  section_id: 'header',   // aliases: section_name, name, id
  type: 'text',           // becomes layer_type
  text: 'Hello',          // alias: content
  colour: '0,0,0',
  size: 24,
  bold: true
}
```

Or an object keyed by section name:

```js
sections: {
  header: { type: 'text', text: 'Hello' },
  body:   { type: 'text', text: 'Body' }
}
```

`add_section()` normalizes:

- `section_id` is chosen from `section_id`, `section_name`, `name`, or `id`.
- `section_name` is kept for convenience.
- `type` defaults to `'section'`; `layer_type` is derived later.
- Insertion order is preserved in `_sectionOrder`.
- Re-adding the same id replaces the config but does not duplicate the order.

### Methods

| Method | Behavior |
|--------|----------|
| `add_section(s)` | normalize, store, stamp `modified_at` |
| `remove_section(id)` | delete and remove from order |
| `get_section(id)` | section or `null` |
| `get_sections()` | ordered array |
| `get_section_ids()` | ordered id array |
| `has_section(id)` | boolean |
| `set_property(name, value)` | set any component field |
| `set_section_property(id, prop, value)` | throw if the section is missing |
| `render()` | build a DOM element through `html_generator.createElement()` |
| `get_element()` | last rendered element |
| `serialize()` / `toJSON()` | plain object for caching |
| `generate_html()` | build-time HTML string |
| `bundle()` | `{ component_id, js, html, sections, timestamp }` |
| `hydrate(container)` | call `html_generator.hydrate()` |
| `bind_section(id, fn)` | register a hydration hook |
| `touch()` | update `modified_at` |

`bind_section()` is how runtime behavior is attached to generated HTML:

```js
card.bind_section('cta', (el, section) => {
  el.addEventListener('click', () => console.log('clicked'));
});
```

---

## 2. HTML generation

File: `html_generator.js`

### Deterministic ids

```js
sanitizeSectionName('Hero Title'); // 'hero-title'
sectionId('Hero Title');           // 'section-hero-title'
```

Rules:

1. trim,
2. lowercase,
3. whitespace -> `-`,
4. everything outside `[a-z0-9_-]` -> `-`,
5. collapse repeated `-`,
6. trim leading/trailing `-`,
7. empty result -> `unknown`.

The component container id is `sectionId(component_id)`.

### `generateSectionHTML(section)`

1. Normalizes the section (`name`, `section_id`, `layer_id`, `layer_type`,
   default `position`).
2. Builds a style string from `layerToStyle()`:
   - position and size,
   - colour, opacity, corners, rotation,
   - text font, size, spacing, weight, decoration,
   - image and shape specifics,
   - input specifics.
3. Emits markup by type:
   - text -> `<div>` with styled spans,
   - image -> `<img>` inside a clipping `<div>`,
   - shape -> SVG polygon or styled div,
   - input -> `<input>` or a list of labelled inputs,
   - framework -> a placeholder box for React/Angular.
4. Always includes `id="section-{name}"` and `data-section-id`.

### `generateComponentHTML(componentConfig)`

Requires `component_id`. Produces:

```html
<div id="section-card" class="crescent-component"
     data-component-id="card"
     style="width:...;height:...;position:relative;overflow:hidden;box-sizing:border-box">
  ...sections...
</div>
```

`size` numbers become `px`; strings are used as-is; missing size becomes
`auto`.

### `generatePageHTML(pageConfig)`

Requires `page_id`. Produces a page `<div>` at design size with one absolutely
positioned child per object:

```html
<div id="section-home" class="crescent-page" data-page-id="home"
     style="width:1200px;height:800px;position:relative;overflow:hidden;background-color:...">
  <div id="section-hero" class="crescent-object" data-object-id="hero"
       style="position:absolute;left:calc(50% + 0px);top:calc(50% - 0px);
              transform:translate(-50%, -50%);z-index:0;width:...;height:...;
              overflow:hidden;box-sizing:border-box">
    ...layer sections...
  </div>
</div>
```

This is the build-time adapter for the classic page model. It does not include
the runtime renderer, triggers, transitions, or resize observer.

### Exported helpers

| Export | Purpose |
|--------|---------|
| `sanitizeSectionName(name)` | normalize a section name |
| `sectionId(name)` | `section-` prefix |
| `parseColour`, `parseOpacity`, `parseRoundedCorners`, `parseRotate` | style parsing |
| `escapeHtml` | attribute/text escaping |
| `layerToStyle`, `styleObjectToString` | style construction |
| `normalizeSections`, `normalizeSectionForHTML` | section normalization |
| `generateSectionHTML`, `generateComponentHTML`, `generatePageHTML` | HTML output |
| `applyBuiltInCSS(element, layerConfig)` | apply styles to an existing element |
| `createElement(componentConfig)` | client-side fallback creation |
| `hydrate(container, component)` | connect HTML to JS |
| `calculatePolygonPoints` | polygon geometry |

---

## 3. Hydration

`hydrate(container, component)` runs in the browser and returns:

```js
{
  hydrated: ['header', 'body'],
  missing: ['cta'],
  allHydrated: false
}
```

Algorithm:

1. Normalize the component's sections.
2. For each section, compute `sectionId(section.name)`.
3. Look up the element:
   - `document.getElementById(id)` when the root is `document`,
   - `root.querySelector('#' + CSS.escape(id))` otherwise,
   - fall back to `document.getElementById(id)`.
4. If found:
   - `applyBuiltInCSS(el, section)`,
   - set `data-hydrated="true"`,
   - set `data-component-id`,
   - call `section.onHydrate(el, section)` if present,
   - call `component._bindings[name]` and `component._bindings[section_id]`.
5. If missing, add the name to `missing`.

In Node (no `document`), `hydrate()` returns the generated HTML string instead of
a report.

Hydration does **not** throw when sections are missing. Callers must inspect
`allHydrated`.

---

## 4. Bridging `rocket.js`

`rocket.hydrate(container, component)` is a thin wrapper that adds two
conveniences:

- a string container is resolved with `getElementById()` then
  `querySelector()`,
- a string component is looked up in `_components`, then via `get_component()`.

It throws if either side cannot be resolved.

`rocket.generate_html()` and `rocket.generate_page_html()` are direct
`HtmlGenerator` calls.

---

## 5. Bundling a component

`Bundler.bundle_component(component)` returns:

```js
{
  component_id: 'card',
  js: {                       // JSComponent.serialize()
    component_id: 'card',
    component_name: 'card',
    component_enabled: true,
    size: { width: 300, height: 200 },
    style: {},
    className: '',
    sections: [ ... ],
    modified_at: 1234567890
  },
  html: '<div id="section-card" ...>...</div>',
  sections: [
    { name: 'header', id: 'section-header', layer_type: 'text', layer_id: 'header' }
  ],
  timestamp: 1234567890
}
```

If the input is a real `JSComponent`, the bundler calls `component.bundle()` and
gets exactly the shape above.

A **plain config object** takes a different branch. Its `js` payload is narrower:

```js
{
  component_id: 'card',
  size: { width: 300, height: 200 },
  sections: [ ... ],
  page_position: { x: 0, y: 0 },
  page_index: 0,
  modified_at: 1234567890
}
```

In that branch the bundler also generates the HTML itself with
`generateComponentHTML(component)` and builds `sections[].id` with
`htmlGenerator.sectionId(name)`, so ids stay consistent with the markup.

If a `ComponentCache` is attached, the bundler stores the entry with HTML:

```js
cache.store_component_with_html(cacheObj, payload.js, payload.html)
```

Cache failures are caught and logged; bundling still succeeds.

---

## 6. Bundling a page

`Bundler.bundle_page(page)` supports both `RocketPage` instances and plain page
configs.

For a `RocketPage` it converts:

- `page.objects` Map -> `objects_config` array,
- each object's `layers` Map -> `layers_config` array,
- `position` Map -> `position_config` object,
- `index` Map -> `index_config` object.

It then calls `generatePageHTML(pageConfig)`.

If the page has `_jsComponents` (a Map, array, or object), each component's HTML
is appended before the last `</div>` of the page. This is a string splice, not a
DOM operation.

The returned payload has `page_id`, `js`, `html`, `bundles`, and `timestamp`.

Note: page bundling does not use the cache for real object HTML. It stores a
synthetic placeholder section per object when a cache is attached.

---

## 7. About webpage

File: `about_generator.js`

`generateAboutWebpageText(options)` reads the actual frontend source files and
produces a plain-English explanation.

- `readFrontendModules()` scans `FRONTEND_DIR` (`src/phase1/frontend`) and
  records module names and descriptions from file headers.
- `describeLayerTypes()` lists layer types and what they do.
- `describeSectionPlain(section)` explains one JS-First section.
- `generateCustomPageBreakdown(components, page)` explains the actual objects,
  layers, colours, and text passed to `component()`, `object()`, and `page()`.
- `writeAboutWebpage(outPath, options)` writes the text, creating directories.

The bundler writes the result to:

1. `<outputDir>/about-webpage.txt`,
2. `code/about-webpage.txt` (repository copy).

`options` may include `{ version, components, page }`. The version is passed
from `bundle_all()`.

---

## Verified gaps

1. **The version is hardcoded.** `Bundler.bundle_all()` writes
   `version: '2.7.0'`. It is not read from `package.json`, so a release bump
   silently produces bundles labelled with the old version unless this string is
   edited.

2. **`JSComponent.bundle().sections[].id` uses its own sanitizer.** It lowercases
   and replaces spaces/invalid characters, but it does not collapse repeated
   dashes or handle leading/trailing dashes the way
   `html_generator.sanitizeSectionName()` does. For unusual names the bundle
   metadata id can differ from the generated HTML id.

3. **`hydrate()` has a precedence bug in its selector expression.**

   ```js
   el = root.querySelector('#' + CSS.escape ? CSS.escape(sid) : sid)
   ```

   Because `+` binds before `?:`, this evaluates as
   `('#' + CSS.escape) ? CSS.escape(sid) : sid`. The selector passed to
   `querySelector` is `CSS.escape(sid)` — for example `section-header`, which is
   a **tag** selector, not an id selector. It normally returns `null`, and the
   `|| document.getElementById(sid)` fallback saves the lookup. If `CSS` is not
   defined, the reference throws and the outer `catch` also falls back to
   `getElementById`. The code works by accident; the intended expression is
   `root.querySelector('#' + CSS.escape(sid))`.

4. **`generatePageHTML()` emits static HTML only.** It does not include triggers,
   transitions, resize behavior, or hydration hooks. A page built this way is a
   snapshot, not a live Crescent page.

5. **`JSComponent.render()` requires a DOM.** It calls
   `html_generator.createElement()`, which returns `null` when `document` is
   undefined. The fallback then also returns `null`.

6. **The component cache stores HTML for object-like inputs too.** When a plain
   object with `layers` is serialized, the cache generates HTML with
   `component_id = object_id`. Those synthetic component ids share the same
   namespace as real JS-First component ids, so a name collision can return the
   wrong cached HTML.

7. **`rocket.build_page_bundle(page, extraComponents)` drops
   `extraComponents`.** It calls `bundler.bundlePage(page, extraComponents)`,
   but `Bundler.bundlePage(p)` is a one-argument alias for `bundle_page(p)`.
   Extra components are silently ignored; put them on `page._jsComponents`
   instead.
