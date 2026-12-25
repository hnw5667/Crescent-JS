# Request and Render Flow

This document follows a Crescent-JS application end to end. There are four
distinct flows:

1. **App startup** — `crescent run app.js`.
2. **Build** — `crescent build app.js`.
3. **API request** — an HTTP request into `api_make`.
4. **Browser render** — a page rendered, navigated, scaled, and hydrated.

They share the same singleton, but a given application usually uses only some of
them.

---

## 1. App startup (`crescent run`)

```mermaid
sequenceDiagram
    participant Shell
    participant Bin as cli/bin.js
    participant Run as cli/run.js
    participant App as app.js
    participant R as rocket singleton
    participant Srv as api_make

    Shell->>Bin: crescent run app.js 8080
    Bin->>Run: require('./run.js')
    Run->>Run: parse argv[2..]
    Run->>Run: resolvePort(8080)
    Run->>Run: process.env.PORT = '8080'
    Run->>Run: process.env.CRESCENT_RUN = '1'
    Run->>App: require(resolve(cwd, 'app.js'))
    App->>R: use frontend/backend/data/auth
    App->>Srv: api_make({...}).start()
    Srv-->>App: Promise resolves when listening
    Run-->>Shell: log "app.js running on port 8080"
```

Key behavior in `run.js`:

- `crescent run` **requires** the app file. It does not sandbox or copy it.
- The port precedence is `argv[2] > PORT > 3000`.
- `process.env.PORT` is set **before** the app is required, so an app can read
  it at module scope.
- The process stays alive because the app's HTTP server keeps the event loop
  busy. If the app creates no server, the process exits naturally.
- `require` cache is only deleted for `crescent build`, not for `run`.

### What the app file typically does

```js
const crescent = require('crescent-js');

const page = crescent.page({ page_id: 'home', size: { width: 1200, height: 800 } });
const layer = crescent.layer({ layer_id: 'title', layer_type: 'text', text: 'Hi' });
const object = crescent.object({ object_id: 'hero', size: { width: 600, height: 200 } });

object.add_layer(layer);
page.add_object(object);

const api = crescent.api_make({ api_id: 'main', port: process.env.PORT || 3000 });
api.add_endpoint('GET', '/health', (req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/octet-stream' });
  res.end(crescent.compress({ ok: true }));
});
api.start();
```

Registration order matters for z-index defaults but not for references: layers
can be created before the object that holds them.

---

## 2. Build (`crescent build`)

`crescent build` is only for the JS-First component path. It does not render the
classic page/object/layer tree.

```mermaid
flowchart TD
    A["crescent build app.js outDir"] --> B["require app.js"]
    B --> C["collect crescent._components"]
    C --> D{"registry empty?"}
    D -->|yes| E["inspect module.exports for component-like values"]
    D -->|no| F["use registry"]
    E --> F
    F --> G["deduplicate by component_id"]
    G --> H["new ComponentCache(); cache.enable()"]
    H --> I["new Bundler({ outputDir, cache })"]
    I --> J["bundler.build(components)"]
    J --> K["bundle.json"]
    J --> L["html/<id>.html"]
    J --> M["js/<id>.json"]
    J --> N["about-webpage.txt"]
    N --> O["also overwrite code/about-webpage.txt"]
```

Details:

- `delete require.cache[require.resolve(file)]` ensures a fresh module load.
- Components are read from `crescent._components`.
- If that registry is empty, the CLI inspects the app's exports:
  - a single component-like export,
  - an array of them,
  - or an object whose values are component-like.
- "Component-like" means it has `component_id` (or `componentId`) **and** one of
  `sections`, `_sectionOrder`, or `get_sections`.
- Duplicates are removed by id.
- `cache.enable()` writes the tracker marker, so the build turns the cache on
  for the output directory's process. The cache file lives in
  `./crescent_cache` unless configured elsewhere.
- The bundler writes `about-webpage.txt` into the output directory **and**
  overwrites `code/about-webpage.txt` (`path.join(__dirname, '..', '..', '..',
  'about-webpage.txt')`).

### Build output shape

```text
crescent_build/
  bundle.json
  about-webpage.txt
  html/
    <component-or-page-id>.html
  js/
    <component-or-page-id>.json
```

`bundle.json`:

```json
{
  "version": "2.7.0",
  "generated_at": "ISO-8601",
  "bundles": [
    {
      "component_id": "card",
      "js": { "component_id": "card", "sections": [] },
      "html": "<div ...>",
      "sections": [{ "name": "header", "id": "section-header" }],
      "timestamp": 0
    }
  ]
}
```

For pages the bundle has `page_id`, `js`, `html`, `bundles`, and `timestamp`
instead of `component_id` and `sections`.

The version string is **hardcoded** in `Bundler.bundle_all()`. It is not read
from `package.json`.

---

## 3. API request (`api_make`)

```mermaid
sequenceDiagram
    participant Client
    participant Node as http.Server
    participant Api as ApiMake
    participant MW as Middleware
    participant Route as Endpoint handler
    participant Cipher as cipher.js

    Client->>Node: HTTP request
    Node->>Api: request event
    Api->>Api: set CORS headers
    alt OPTIONS
        Api-->>Client: 204 empty
    else other method
        Api->>Api: collect body chunks
        Api->>Cipher: unwrap(body, secret)
        alt unwrap works
            Cipher-->>Api: JSON or string
        else unwrap fails
            Api->>Api: try JSON.parse, then raw string
        end
        Api->>MW: next() chain
        MW->>Route: final next() reaches _route
        Route->>Route: match method + path
        Route->>Api: req.params, req.query
        Route-->>Client: handler writes response
    end
```

Important behavior:

- The request body is assumed to be a Crescent packet
  (`iv:tag:ciphertext`). If it is not, the server falls back to JSON and then to
  a raw string. This makes the API tolerant of plain clients.
- CORS defaults to `true`. When true, the server reflects the request `Origin`
  or sends `*`. Credentials are only sent when `cors.credentials` is true.
- `OPTIONS` short-circuits with `204`.
- Middleware is a simple array. Each middleware must call `next()`.
- A middleware that throws is not caught. Only endpoint handler exceptions are
  caught and turned into an encrypted 500 packet.
- `404` and `500` responses are encrypted with `prepare(..., this.secret)` and
  sent as `application/octet-stream`.
- Path matching ignores trailing slashes and supports `:param` segments.
- Route order is registration order. The first method+path match wins.

### Response encoding

Handlers are responsible for encoding. Typical patterns:

```js
// encrypted + compressed JSON
res.writeHead(200, { 'Content-Type': 'application/octet-stream' });
res.end(crescent.compress({ ok: true }, secret));

// plain JSON
res.writeHead(200, { 'Content-Type': 'application/json' });
res.end(JSON.stringify({ ok: true }));
```

`api_make` does not automatically encode handler responses.

---

## 4. Browser render and navigation

The classic frontend has no server-side renderer requirement. The browser calls
the same API and gets DOM nodes.

```mermaid
sequenceDiagram
    participant Browser
    participant R as rocket singleton
    participant Renderer
    participant Page
    participant Object
    participant Layer

    Browser->>R: crescent.renderer.mount(container)
    Browser->>Renderer: navigate('home')
    Renderer->>Renderer: pages.get('home')
    Renderer->>Page: render()
    Page->>Page: create page div at design size
    loop objects sorted by index
        Page->>Object: render()
        Object->>Object: create object div, overflow hidden
        loop layers sorted by index
            Object->>Layer: render()
            Layer-->>Object: layer DOM element
        end
        Object-->>Page: object DOM element
    end
    Page-->>Renderer: page DOM element
    Renderer->>Renderer: append into root or container
    Renderer->>Page: _apply_scaling()
    Renderer->>Page: set obj._renderer for triggers
    Renderer->>R: re-attach triggers via window.crescent._triggers
    Renderer->>Browser: history.pushState and document.title
```

### Mount targets

`navigate(page_id)` chooses a target in this order:

1. If `renderer.basehtml(...)` was set, find `renderer.root(selector)`
   (default `#crescent-root`) and replace its children.
2. Otherwise, if `renderer.mount(container)` was called, replace the container's
   children.
3. Otherwise, the page element is created but **not inserted**. `navigate()`
   still applies scaling and returns successfully. This is a common cause of
   "nothing appears".

`basehtml()` accepts an HTML string or a file path. In `navigate()` it is only
used as a flag; the string itself is not injected. `render_full_page()` is the
method that actually reads the file and injects HTML.

### Scaling

After mounting, `navigate()` calls `page._apply_scaling()`:

```js
scaleX = container.clientWidth / originalWidth;
scaleY = container.clientHeight / originalHeight;
scale  = Math.min(scaleX, scaleY);
pageElement.style.transform = `scale(${scale})`;
pageElement.style.transformOrigin = 'top left';
container.style.width  = `${originalWidth  * scale}px`;
container.style.height = `${originalHeight * scale}px`;
```

The page is always rendered at its design size and then uniformly shrunk or
grown. Aspect ratio is preserved. The container is resized to the scaled size
and centred with `margin: 0 auto`.

A `ResizeObserver` is installed on the parent element the first time the page is
navigated to (`page._needsObserverSetup`). Subsequent container resizes call
`_apply_scaling()` again.

### Trigger re-attachment

`Renderer.navigate()` loops over `window.crescent._triggers` and calls
`trigger.tryAttach()`. This is why `window.crescent` must exist in a browser:
the renderer does not import the facade, so the global is its only handle.

`Trigger.tryAttach()` resolves the element in three ways:

1. a direct `_layer` reference,
2. `window.crescent._layers[layer_id]`,
3. `document.querySelector('[data-layer-id="..."]')`.

If the element is missing, the trigger stays pending. It is retried on the next
navigation.

---

## JS-First hydration flow

Hydration is separate from `navigate()`. The generated HTML must already be in
the document.

```mermaid
sequenceDiagram
    participant Build as Build step
    participant Server
    participant Browser
    participant Hyd as html_generator.hydrate
    participant Comp as JSComponent

    Build->>Build: generateComponentHTML(component)
    Build-->>Server: bundle.json + html/*.html
    Server-->>Browser: HTML + JS
    Browser->>Hyd: crescent.hydrate(container, component)
    Hyd->>Hyd: querySelectorAll('[id^="section-"]')
    loop each component section
        Hyd->>Hyd: find element by section id
        Hyd->>Comp: call binding for section
        alt element missing
            Hyd->>Hyd: add to missing list
        end
    end
    Hyd-->>Browser: { hydrated, missing, allHydrated }
```

`hydrate()`:

- Accepts a container element or a selector string.
- Accepts a component instance or a component id string.
- Looks for elements by `section-{name}` id.
- Calls `component._bindings[name]` and `component._bindings[section_id]` when
  present.
- Applies built-in CSS through the generated markup, not at hydration time.
- Returns a report; it does not throw on missing sections.

See [05-js-first.md](05-js-first.md) for the full component and HTML contract.

---

## Failure points worth knowing

| Symptom | Likely cause |
|---------|--------------|
| `navigate()` logs "page not found" | `page_id` mismatch, or `page.navigate_to()` adds a leading slash that the registry does not have |
| Nothing renders after `navigate()` | No `basehtml()` and no `mount()`, or the mount container is empty |
| Page is tiny or huge | Container has no height, so `clientHeight` is 0 and `Math.min` collapses the scale |
| Triggers do nothing | `window.crescent` is not set, or the layer element has no `data-layer-id` |
| API body is a string | Client sent plain JSON and the fallback path was used |
| API 500 on a valid route | Handler threw; response is encrypted, so read it with `crescent.decompress` |
| Build finds no components | App used classic pages, not `crescent.component()` |

---

## Verified gaps

1. **`Page.navigate_to(page_id)` calls `renderer.navigate('/' + page_id)`.** The
   renderer looks up the raw key in its `Map`. Unless pages were registered with
   a leading slash, navigation through `page.navigate_to()` fails with
   `Page "/home" not found`.

2. **`Renderer.navigate()` expects `page.objects` to be a `Map`.** It iterates
   `for (const [id, obj] of page.objects)`. A plain object would throw. The
   renderer only officially supports `RocketPage` instances.

3. **`Renderer.basehtml()` does not inject the base HTML in `navigate()`.** It
   only switches the mount strategy to the root selector. The base document must
   already be the current document.

4. **`_apply_scaling()` reads `container.clientHeight`.** If the container has no
   explicit height and its content is absolutely positioned, `clientHeight` can
   be 0. The guard only checks the design size, not the viewport size, so the
   scale becomes 0 and the page disappears.

5. **`render_full_page()` cannot run in plain Node without a DOM.** It calls
   `page.render()`, which calls `document.createElement`.
