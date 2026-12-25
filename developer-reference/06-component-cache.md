# Component Cache

The component cache is the optimisation behind TaskID `10025`. It lets the
server send only a component id and a location when the browser already has the
component, instead of resending the full component.

The optimisation is **opt-in**. It is active only when a tracker marker file
exists. If the marker is absent, every component is sent normally.

File: `code/src/phase1/frontend/component_cache.js`

---

## 1. Files and defaults

| Setting | Default |
|---------|---------|
| `cache_dir` | `./crescent_cache` (from `process.cwd()`) |
| `cache_file` | `components-cache.json` |
| `cache_path` | `<cache_dir>/<cache_file>` |
| `tracker_dir` | `<cache_dir>/.crescent-tracker` |
| tracker marker | `<tracker_dir>/.tracker` |
| legacy file | `components-chacke.json` |

### Migration

In the constructor, if the legacy file exists and the new file does not, the
legacy file is copied to `components-cache.json`. The legacy file is left in
place. This keeps old projects working after the spelling fix.

### Enabling and disabling

```js
const cache = crescent.component_cache();
cache.enable();   // mkdir tracker dir, write .tracker
cache.disable();  // set _enabled = false, unlink .tracker
cache.is_enabled();
cache.has_tracker(); // checks the marker file
```

`enable()` writes:

```json
{ "enabled": true, "created_at": 1234567890 }
```

`disable()` deletes the marker but leaves the cache file and folder.

`crescent build` calls `cache.enable()` automatically, so a build turns the
optimisation on for any code that later uses the same cache directory.

---

## 2. Cache file format

`components-cache.json` is a JSON array:

```json
[
  {
    "id": "card",
    "stored_at": 1234567890,
    "component": {
      "component_id": "card",
      "component_name": "card",
      "size": { "width": 300, "height": 200 },
      "style": {},
      "className": "",
      "sections": [],
      "section_ids": [],
      "component_enabled": true,
      "position": { "x": 0, "y": 0 },
      "index": 0,
      "html": "<div id=\"section-card\" ...>...</div>",
      "_html": "<div id=\"section-card\" ...>...</div>"
    },
    "html": "<div id=\"section-card\" ...>...</div>"
  }
]
```

`html` always sits on the entry. `component.html` and `component._html` appear
once the entry has been refreshed by `store_html()`; a brand-new entry created
by `store_html()` stores `html` only at the entry level.

For object-like inputs the entry shape is:

```json
{
  "id": "hero",
  "stored_at": 1234567890,
  "component": {
    "object_id": "hero",
    "size": { "height": 400, "width": 300 },
    "position": { "x": 0, "y": 0 },
    "index": 0,
    "layers": [ { "layer_id": "title", "layer_type": "text", "text": "Hi" } ],
    "page_position": { "x": 0, "y": 0 },
    "page_index": 0,
    "html": "...",
    "_html": "..."
  },
  "html": "..."
}
```

### Serialized layer fields

`_serialize_layer()` keeps a fixed allowlist and then adds JSON-safe extras:

```text
layer_id, layer_type, position, index, colour, opacity, size, text,
image_location, layer_vertices, input_method, rotate, bg_layer,
object_id, page_position, page_index, code, framework
```

Extras are included only if they are string, number, boolean, or array. Nested
objects and `Map`s are skipped. This keeps the cache JSON-safe but means custom
object-valued layer fields are not cached.

---

## 3. The decision: normal, update, or reuse

```mermaid
flowchart TD
    A["resolve_component(object, pagePosition, pageIndex)"] --> B{"tracker enabled?"}
    B -->|no| C["serialize + generate HTML"]
    C --> D["return { type: 'normal', component }"]
    B -->|yes| E["id = object_id | component_id | id"]
    E --> F["modified = object.modified_at or now"]
    F --> G["cached = get_cached(id)"]
    G --> H{"cached missing OR modified > stored_at?"}
    H -->|yes| I["store_component(object)"]
    I --> J["return { type: 'update', id, position, index, component, html? }"]
    H -->|no| K{"cached html exists?"}
    K -->|yes| L["return { type: 'reuse', id, position, index, html }"]
    K -->|no| M["return { type: 'reuse', id, position, index }"]
```

### Meaning of each result

| Type | What the server should send |
|------|-----------------------------|
| `normal` | the whole serialized component; the cache is off |
| `update` | id + position + index + component payload; the client replaces its cached copy |
| `reuse` | id + position + index (+ html when known); the client uses its cached copy |

### Freshness rule

A component is stale when:

```text
modified_at > cached.stored_at
```

- `modified_at` comes from `object.modified_at` or `object.modifiedAt`.
- A `Date` is converted with `getTime()`.
- A string is parsed with `Date.parse()`.
- A number is used directly.
- A missing or invalid value becomes `Date.now()`, which makes the component
  **always fresh** and therefore always an update.

This is deliberately conservative: unknown timestamps cause a resend, never a
stale reuse.

### Position and index

`resolve_component(object, pagePosition, pageIndex)` prefers explicit arguments,
then `this.config.position`, then the object's own fields:

- `_get_position()` -> `page_position`, then a non-Map `position` with `x`, then
  `{x:0,y:0}`.
- `_get_index()` -> `page_index`, then a numeric `index`, then `0`.

The position and index are **not** part of the cache entry identity. They are
returned with every result because the same component can be placed in several
locations.

---

## 4. Store, read, and clear

| Method | Behavior |
|--------|----------|
| `store_component(object, component?)` | serializes, ensures HTML, upserts by id, stamps `stored_at`, saves |
| `store_html(id, html, js)` | upserts only the HTML and JS payload |
| `store_component_with_html(object, js, html)` | compatibility shim used by the bundler; delegates to `store_html()` when it can derive an id |
| `get_cached(id)` | entry or `null` |
| `get_cached_html(id)` | `entry.html`, then `component.html`, then `component._html` |
| `load_cache()` | array, or `[]` on missing/invalid file |
| `save_cache(entries)` | mkdir + pretty-printed JSON |
| `clear()` | deletes the cache file |

`load_cache()` swallows all errors. A corrupt file is treated as an empty cache
and is overwritten on the next store.

There is no locking. Concurrent writers can overwrite each other's entries.

---

## 5. Building a page payload

`build_page_payload(page)`:

1. Collects objects from `page.objects` (Map, array, or object).
2. Collects JS-First components from `page._jsComponents`.
3. If neither exists and `page` is an array, uses the array itself.
4. For every item, resolves the page position and index from `page.position`
   and `page.index` (Map or plain object).
5. Calls `resolve_component()` once per item.
6. Returns `{ components: [...] }`.

`build_page_payload_with_html(page)` calls the above, then fills any missing
`html` from `component.html` or `get_cached_html(id)`.

`rocket.render_page_payload(page, config)` merges the page's own config with the
payload:

```js
Object.assign({}, pageConfig, cache.build_page_payload(page))
```

`pageConfig` is `page.config` when the page exposes one, otherwise
`{ page_id: page.page_id }`. `RocketPage` does not define a `config` property,
so in practice the result is `{ page_id, components: [...] }`. It is a
server-to-client payload; no transport is imposed. The application decides how
to serialize it (`compress`, plain JSON, etc.).

---

## 6. End-to-end usage

```js
const cache = crescent.component_cache({ cache_dir: './crescent_cache' });
cache.enable();

// Server side
const payload = crescent.render_page_payload(page);
res.end(crescent.compress(payload, secret));

// Browser side (conceptual)
const data = crescent.decompress(body, secret);
for (const item of data.components) {
  if (item.type === 'reuse') {
    mountCached(item.id, item.position, item.index);
  } else {
    // 'normal' or 'update'
    mountFresh(item.component.html || item.component, item.position, item.index);
    saveToBrowserCache(item.id, item);
  }
}
```

The framework provides the decision and the payload. It does **not** ship a
browser-side cache store. Implementing `mountCached` / `saveToBrowserCache` is
application code.

---

## 7. Interaction with the bundler

`bundler.bundle_component(component)` builds a cache object:

```js
{
  object_id: payload.component_id,
  size: payload.js.size,
  layers: payload.js.sections,
  page_position: payload.js.page_position,
  page_index: payload.js.page_index,
  modified_at: payload.js.modified_at,
  _generatedHtml: payload.html
}
```

Then calls `store_component_with_html(cacheObj, payload.js, payload.html)`.

Cache errors are caught and logged. A failed cache write does not fail the
build.

`bundler.bundle_page(page)` stores a synthetic placeholder section per object,
not the object's real rendered HTML. If you need real per-object HTML in the
cache, generate and store it explicitly.

---

## Verified gaps

1. **The optimisation requires a browser-side cache store that does not exist in
   this package.** `resolve_component()` returns `reuse` entries, but nothing in
   `src/` reads the browser's copy and mounts it. The test suite exercises the
   server decision only.

2. **`store_component()` always writes HTML.** For large pages this makes the
   cache file grow with full markup, including duplicate `html` and `_html`
   fields on the same entry.

3. **`store_component_with_html()` can mis-handle calls without an id.** If the
   first argument has no `object_id`, `component_id`, or `id`, it delegates to
   `store_html(object, js, html)`. In that path `object` becomes the id, which
   may be an object and therefore an invalid JSON key.

4. **No cache eviction.** Entries are never removed except by `clear()` or by
   replacing the same id. Long-lived projects accumulate entries.

5. **The tracker is checked only at construction.** `_enabled` is set once in the
   constructor. Creating the marker later does not flip an existing instance;
   call `enable()` or construct a new instance.

6. **`_serialize_layer()` drops nested data.** Custom layer fields that are
   objects (for example a nested style map) are omitted from the cache, so a
   cached component can render differently from a freshly sent one.
