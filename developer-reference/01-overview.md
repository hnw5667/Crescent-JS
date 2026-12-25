# Overview

Crescent-JS is a full-stack JavaScript framework delivered as a single
CommonJS package. It provides four things in one dependency graph:

1. **A declarative frontend** made of pages, objects, and layers.
2. **A JS-First component path** that generates HTML at build time and hydrates
   it in the browser.
3. **Backend primitives** (functions, branches, loops, HTTP servers, outbound
   requests, encrypted tunnels).
4. **A data and auth layer** (file database, Tabel tables, users, sessions,
   OAuth, compression, encryption).

There is no compiler, no virtual DOM, and no runtime framework bundle. The
browser receives a normal JavaScript program that calls the Crescent API and
builds DOM nodes.

---

## Source layout

```text
crescent-js-docs/
  code/                      npm package root
    package.json             name, version, bin, types, files
    index.d.ts               public TypeScript surface
    about-webpage.txt        generated explanation for the bundled app
    src/
      rocket.js              singleton API and subsystem wiring
      cli/
        bin.js               executable shim
        run.js               run / build / tabels dispatch
        app_build.js         folder -> standalone zip
      phase1/
        frontend/            page, object, layers, renderer, JS-First, cache
        backend/             function, conditional, loop, boolean, collect,
                             api_make, api_call, tunnel
        database/            file_manager, query_engine, syntax, live_search,
                             tabel
        auth/                signup, login, oauth, password, cookie, db_schema
        cipher.js            AES-256-GCM + gzip packet format
  docs/                      human documentation (markdown)
  developer-reference/       this folder
  examples/                  contact-form and auth-system apps
  tasks/                     tasks.yaml and version.yaml
  scripts/update-version.mjs version status stamping
  website/                   Next.js documentation site
  test assets                inside code/test
```

Only `code/` is published to npm. The `package.json` `files` array confirms it:
`src/cli/`, `src/phase1/`, `src/rocket.js`, `about-webpage.txt`, `index.d.ts`,
`LICENSE`, and `README.md`.

---

## The frontend model in one picture

```mermaid
flowchart TD
    App["crescent.page(config)"] --> Page["RocketPage"]
    Page -->|"owns 0..n"| Obj["RocketObject"]
    Obj -->|"owns 0..n"| Layer["BaseLayer subclass"]
    Layer --> Text["TextLayer"]
    Layer --> Image["ImageLayer"]
    Layer --> Shape["ShapeLayer"]
    Layer --> Input["InputLayer"]
    Layer --> Framework["FrameworkLayer (react / angular)"]

    Page -->|"position + index maps"| Obj
    Obj -->|"position + index maps"| Layer
    Page -->|"render()"| DOM["DOM element"]
    Obj -->|"render()"| DOM
    Layer -->|"render()"| DOM
```

A **page** defines a cartesian plane (width × height) and a background. It holds
objects in a `Map`, plus parallel `Map`s for each object's position and z-index.

An **object** defines its own smaller cartesian plane. It holds layers the same
way: a `Map` of layers plus position and z-index maps. Objects clip anything
outside their bounds (`overflow: hidden`).

A **layer** is the only thing that actually paints. It extends `BaseLayer`,
which owns the shared style fields: colour, opacity, rounded corners, rotation,
size, position, index, and enabled state.

Coordinates are **cartesian**: `(0, 0)` is the centre, positive Y is up. CSS is
positive Y down, so every renderer converts with:

```js
left = width / 2 + x;
top  = height / 2 - y;
```

This is implemented independently in `page.js` and `object.js`.

---

## The public API surface

`rocket.js` is the only import a normal application needs:

```js
const crescent = require('crescent-js');
```

### Frontend factories

| Method | Returns | Registry |
|--------|---------|----------|
| `layer(config)` | `ImageLayer`, `ShapeLayer`, `TextLayer`, `InputLayer`, or `FrameworkLayer` | `_layers[layer_id]` |
| `object(config)` | `RocketObject` | `_objects[object_id]` |
| `page(config)` | `RocketPage` plus renderer registration | `_pages[page_id]` |
| `transition(config)` | `Transition` | `_transitions[transition_id]` |
| `trigger(config)` | `Trigger` | `_triggers[trigger_id]` |
| `responsive(config)` | `Responsive` | `_responsive` (single slot) |
| `component(config)` | `JSComponent` | `_components[component_id]` |

`layer()` detects framework layers first. A `layer_id` of `react`, `angular`, or
`react:<name>` / `angular:<name>`, or a `layer_type` of `react` / `angular`,
creates a `FrameworkLayer`. Otherwise the `layer_type` switch decides the class.
An unknown type throws.

### JS-First helpers

| Method | Purpose |
|--------|---------|
| `generate_html(component)` | Build-time HTML for one component |
| `generate_page_html(page, components)` | Build-time HTML for a page |
| `bundler(config)` | Lazily creates the shared `Bundler` |
| `build_bundle(componentOrPage, config)` | Detects page vs component and bundles it |
| `build_page_bundle(page, extraComponents, config)` | Bundles a page |
| `hydrate(container, component)` | Connects generated HTML to JS logic |
| `get_component(id)` / `get_components()` | Read the component registry |
| `generate_about_webpage(options)` / `write_about_webpage(path, options)` | Plain-English frontend explanation |

### Backend factories

| Method | Class |
|--------|-------|
| `function(config)` | `RocketFunction` |
| `conditional(config)` | `Conditional` |
| `loop(config)` | `Loop` |
| `boolean(config)` | `RocketBoolean` |
| `collect(config)` | `Collect` |
| `api_make(config)` | `ApiMake` (registered in `_apis`) |
| `api_call(config)` | `ApiCall` (not registered, returned directly) |

### Utilities

| Method | Behavior |
|--------|----------|
| `print`, `add`, `subtract`, `multiply`, `divide`, `sqrt`, `sin`, `cos`, `tan`, `get_timestamp` | Small helpers; `divide` throws on zero |
| `redirect(url)` | Sets `window.location` in a browser |
| `connect_and_pull(url, options)` | `fetch` + `cipher.unwrap` with JSON/raw fallback |
| `compress(data, secret?)` | gzip, or encrypted packet when a secret is given |
| `decompress(data, secret?)` | inverse of `compress` |
| `tunnel(config)` | Creates or reuses a singleton `EncryptedTunnel` |
| `component_cache(config)` | Lazily creates the singleton `ComponentCache` |
| `render_page_payload(page, config)` | Page config + cache resolutions |
| `render_page_payload_with_html(page, config)` | Same, guaranteeing `html` fields |

### Data and auth

| Method | Behavior |
|--------|----------|
| `db` | `DatabaseSyntax` over the query engine |
| `liveSearch` | `LiveSearch` over the query engine |
| `table`, `tabel`, `create_table`, `create_tabel`, `get_table`, `get_tabel`, `list_tables`, `list_tabels`, `drop_table`, `drop_tabel` | Tabel manager wrappers |
| `tabels`, `tables`, `tabelManager` | The `TabelManager` itself |
| `auth` | Getter that builds `{ signup, login, oauth, password, cookie }` |

---

## Runtime lifecycle

```mermaid
sequenceDiagram
    participant App as App file
    participant R as rocket.js singleton
    participant Sub as Subsystems
    participant Srv as api_make server
    participant Browser

    App->>R: require('crescent-js')
    R->>Sub: construct FileManager, QueryEngine, DB, LiveSearch, TabelManager, Password, Cookie, Renderer
    App->>R: crescent.page() / object() / layer()
    R->>Sub: store instances in registries
    App->>R: crescent.api_make({ port })
    R-->>App: ApiMake
    App->>Srv: start()
    Srv-->>App: listening
    Browser->>Srv: request
    Srv->>Srv: unwrap body, run middleware, match route
    Srv-->>Browser: prepare(response)
```

Two independent paths coexist:

- **Classic path** — application code calls the frontend factories and renders
  in a browser (or the app returns HTML through `renderer.render_full_page`).
- **JS-First build path** — application code calls `crescent.component()`, then
  `crescent build app.js` produces `bundle.json`, `html/*.html`, `js/*.json`,
  and `about-webpage.txt`.

The framework does not create an HTTP server by itself. A server exists only
after the application calls `api_make(...).start()`.

---

## Data on disk

| Path | Writer | Format |
|------|--------|--------|
| `./crescent_data/<collection>.json.enc` | `FileManager` | AES-256-GCM packet containing JSON |
| `./crescent_data/.tabel_<name>/` | `Tabel` | plain `meta.json` and `part_N.json` |
| `./crescent_data/tabel_<name>/` | `Tabel` after `--show` | same, visible folder name |
| `./crescent_cache/components-cache.json` | `ComponentCache` | array of cache entries |
| `./crescent_cache/.crescent-tracker/.tracker` | `ComponentCache.enable()` | JSON marker enabling the cache |
| `./crescent_build/` | `Bundler.build()` | `bundle.json`, `html/`, `js/`, `about-webpage.txt` |
| `<folder>/<App>-standalone.zip` | `app_build` | one folder per target OS |

The default directories are resolved from `process.cwd()` when the module is
loaded. Running the same process from a different directory therefore changes
where data is written.

---

## Version and release state

`tasks/version.yaml` is the source of truth for release status. At the time of
writing:

- `2.6.0` is **Deployed**.
- `2.7.0` is **Testing**, with TaskID `10035` (Framework Layers) and `10036`
  (website webhook removal).
- `code/package.json` already reports `2.7.0`.
- `bundler.bundle_all()` and `app_build` manifests hardcode the string
  `2.7.0`, so a version bump must touch them too.

See [10-cli-tooling-tests-release.md](10-cli-tooling-tests-release.md) for the
release workflow.

---

## Verified gaps

These are real mismatches between stated behavior and implementation. They are
listed here so a maintainer does not trust the wrong source.

1. **`AGENT.md` references `update.sh` at the repository root.** No such file
   exists. The only release helper in the repository is
   `scripts/update-version.mjs`, which stamps `tasks/version.yaml` and
   `tasks/tasks.yaml`. Any workflow description that says "run `update.sh`" is
   currently aspirational.

2. **`app_build.js` claims to scaffold `src-tauri/` and run `tauri build`.**
   The implementation never invokes Tauri or cargo. It copies the selected
   folder into a zip once per target OS, writes `app.manifest.json` and launch
   scripts, and labels the manifest `builder: "tauri"`. There is no Rust project
   and no native binary.

3. **`renderer.render_full_page()` is described as server-side rendering.**
   It calls `page.render()`, which uses `document.createElement`. It therefore
   needs a DOM. The serializer falls back to `require('xmldom')`, but `xmldom`
   is not a dependency, so in plain Node the call fails unless a global DOM and
   `XMLSerializer` are supplied.

4. **`docs/bundling.md` describes a runtime that fetches frontend modules on
   demand.** The shipped `rocket.js` is a normal CommonJS module graph; there is
   no module-fetching loader in `src/`. The runtime size claim is not enforced
   by code in this repository.

5. **`docs/js-first.md` and the website badge say `v2.7.0`, while some
   documentation pages still show `v2.6.0`.** The code version is `2.7.0`.

6. **`window.crescent` is expected by `Trigger` and `Renderer`, but
   `rocket.js` never assigns it.** Only the browser test bundles do
   (`code/test/browser/build.js`). A real page must expose the singleton itself,
   for example `window.crescent = crescent`.
