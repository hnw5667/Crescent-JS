# Architecture

This document explains how the pieces of Crescent-JS connect at the module
level: what owns what, which file may require which, and where a new feature
belongs.

---

## Architectural style

Crescent-JS uses a **singleton facade over small subsystems**.

- The facade is `code/src/rocket.js`.
- Every subsystem is a plain class exported from one file.
- Subsystems do not import the facade. They are passed the collaborators they
  need (for example `QueryEngine` receives a `FileManager`; `Signup` receives a
  query engine).
- The facade is the only place that knows every subsystem. This keeps the graph
  acyclic.
- The frontend classes are intentionally DOM-facing. They call
  `document.createElement` directly instead of using a virtual DOM.

The package is CommonJS. There is no bundler step for consumers and no runtime
dependency.

---

## Dependency graph

```mermaid
flowchart TD
    Rocket["rocket.js"]

    subgraph Frontend
        Base["base_layer.js"]
        Image["image_layer.js"]
        Shape["shape_layer.js"]
        Text["text_layer.js"]
        Input["input_layer.js"]
        Fw["framework_layer.js"]
        Obj["object.js"]
        Page["page.js"]
        Renderer["renderer.js"]
        Transition["transition.js"]
        Trigger["trigger.js"]
        Responsive["responsive.js"]
        JSComp["js_component.js"]
        Html["html_generator.js"]
        Bundler["bundler.js"]
        Cache["component_cache.js"]
        About["about_generator.js"]
    end

    subgraph Backend
        Fn["functions.js"]
        Cond["conditionals.js"]
        Loop["loops.js"]
        Bool["boolean.js"]
        Collect["collect.js"]
        ApiMake["api_make.js"]
        ApiCall["api_call.js"]
        Tunnel["tunnel.js"]
    end

    subgraph Data
        FM["file_manager.js"]
        QE["query_engine.js"]
        Syntax["syntax.js"]
        Search["live_search.js"]
        Tabel["tabel.js"]
    end

    subgraph Auth
        Signup["signup.js"]
        Login["login.js"]
        OAuth["oauth.js"]
        Password["password.js"]
        Cookie["cookie.js"]
        Schema["db_schema.js"]
    end

    Cipher["cipher.js"]

    %% Solid arrows are real require() edges in the source.
    %% Dashed arrows are facade wiring done by rocket.js.
    Image --> Base
    Shape --> Base
    Text --> Base
    Input --> Base
    Fw --> Base
    JSComp --> Html
    Bundler --> Html
    Bundler --> About
    Cache --> Html
    Signup --> Password
    Signup --> Schema
    Login --> Password
    Login --> Cookie
    FM --> Cipher
    ApiMake --> Cipher
    ApiCall --> Cipher
    Tunnel --> Cipher

    Rocket -.-> Base
    Rocket -.-> Image
    Rocket -.-> Shape
    Rocket -.-> Text
    Rocket -.-> Input
    Rocket -.-> Fw
    Rocket -.-> Obj
    Rocket -.-> Page
    Rocket -.-> Renderer
    Rocket -.-> Transition
    Rocket -.-> Trigger
    Rocket -.-> Responsive
    Rocket -.-> JSComp
    Rocket -.-> Html
    Rocket -.-> Bundler
    Rocket -.-> Cache
    Rocket -.-> About
    Rocket -.-> Fn
    Rocket -.-> Cond
    Rocket -.-> Loop
    Rocket -.-> Bool
    Rocket -.-> Collect
    Rocket -.-> ApiMake
    Rocket -.-> ApiCall
    Rocket -.-> Tunnel
    Rocket -.-> FM
    Rocket -.-> QE
    Rocket -.-> Syntax
    Rocket -.-> Search
    Rocket -.-> Tabel
    Rocket -.-> Signup
    Rocket -.-> Login
    Rocket -.-> OAuth
    Rocket -.-> Password
    Rocket -.-> Cookie
    Rocket -.-> Cipher

    Trigger -.->|"reads window.crescent"| Rocket
```

### Reading the graph

| Edge style | Meaning |
|------------|---------|
| solid | a literal `require()` in that file |
| dashed | `rocket.js` constructs, registers, or injects the module |

This distinction matters. `object.js`, `page.js`, `renderer.js`,
`transition.js`, `trigger.js`, and `responsive.js` have **no local require
edges at all**. They work with whatever object they are handed:

- `RocketPage` stores objects in a `Map` and calls `render()` on them.
- `RocketObject` stores layers in a `Map` and calls `render()` on them.
- `RocketRenderer` stores pages and calls `page.render()`.
- `QueryEngine` receives a `FileManager`.
- `DatabaseSyntax` and `LiveSearch` receive a `QueryEngine`.
- Auth handlers receive a `QueryEngine`.

If you add an import to one of these files, you are changing the architecture,
not just the file.

### Allowed directions

| Layer | May require | Must not require |
|-------|-------------|------------------|
| `rocket.js` | anything under `phase1/` | nothing above it |
| `phase1/frontend/*` | other frontend files, `base_layer`, `html_generator` | backend, database, auth, `rocket.js` |
| `phase1/backend/*` | `cipher.js` | frontend, database, auth, `rocket.js` |
| `phase1/database/*` | `cipher.js`, sibling database files | frontend, auth, `rocket.js` |
| `phase1/auth/*` | sibling auth files, a query engine instance | frontend, `rocket.js` |
| `phase1/cipher.js` | Node `crypto`, `zlib` | everything else |

The only intentional cross-layer imports are:

- `Frontend -> html_generator` for build-time HTML and cache serialization.
- `Backend/Database/Auth -> cipher` for packet encoding.
- `Auth -> Database` by **dependency injection**, not by `require`. The facade
  passes `this._queryEngine` into `Signup`, `Login`, and `OAuth`.

---

## The singleton

`rocket.js` ends with:

```js
const rocket = new Rocket();
module.exports = rocket;
module.exports.Rocket = Rocket;
module.exports.parseFrameworkId = parseFrameworkId;
```

Consequences:

- `require('crescent-js')` returns an object instance. Two modules in the same
  process share it.
- `new (require('crescent-js').Rocket)()` creates an isolated second framework
  instance. Tests use this when they need clean state.
- There is no `module.exports.default`, so ES module interop relies on the
  CommonJS default import behavior.

### What the constructor builds

| Field | Type | Purpose |
|-------|------|---------|
| `_pages` | plain object | `page_id -> RocketPage` |
| `_objects` | plain object | `object_id -> RocketObject` |
| `_layers` | plain object | `layer_id -> BaseLayer subclass` |
| `_components` | plain object | `component_id -> JSComponent` |
| `_functions` | plain object | `function_id -> RocketFunction` |
| `_transitions` | plain object | `transition_id -> Transition` |
| `_triggers` | plain object | `trigger_id -> Trigger` |
| `_conditionals` | plain object | `conditional_id -> Conditional` |
| `_loops` | plain object | `loop_id -> Loop` |
| `_booleans` | plain object | `boolean_id -> RocketBoolean` |
| `_collects` | plain object | `collect_id -> Collect` |
| `_apis` | plain object | `api_id -> ApiMake` |
| `_responsive` | `Responsive \| null` | one responsive controller |
| `_renderer` | `Renderer` | one renderer for all pages |
| `_tunnel` | `EncryptedTunnel \| null` | one optional tunnel |
| `_componentCache` | `ComponentCache \| null` | lazy singleton |
| `_fileManager` | `FileManager` | `./crescent_data` |
| `_queryEngine` | `QueryEngine` | wraps the file manager |
| `_db` | `DatabaseSyntax` | public DB API |
| `_liveSearch` | `LiveSearch` | index and fuzzy search |
| `_tabelManager` | `TabelManager` | table system |
| `_password` | `Password` | shared hashing helper |
| `_cookie` | `Cookie` | shared cookie helper |
| `_bundler` | `Bundler \| null` | lazy singleton |

### Lazy versus eager

Eagerly created in the constructor: renderer, file manager, query engine,
database syntax, live search, Tabel manager, password, cookie.

Lazily created on first use: `_componentCache` (via `component_cache()`),
`_bundler` (via `bundler()`), `_tunnel` (via `tunnel()`), auth handlers (via the
`auth` getter, a new handler per call).

`responsive()` always replaces the previous controller. There is no registry of
responsive instances.

---

## Identity and naming rules

### Pages, objects, layers

Identifiers are **user supplied** and used directly as registry keys:

- `page_id`
- `object_id`
- `layer_id`

No sanitization happens at registration. Sanitization only happens when an
identifier becomes part of a file path or HTML id:

- `FileManager._sanitize()` strips everything except `[A-Za-z0-9_-]`.
- `Tabel` folder names strip everything except `[A-Za-z0-9_-]`.
- `html_generator.sanitizeSectionName()` lowercases, replaces whitespace and
  invalid characters with `-`, collapses dashes, and trims dashes.
- `Bundler.build()` sanitizes output file names with
  `replace(/[^a-zA-Z0-9_-]/g, '_')`.

### Section ids

JS-First sections get deterministic ids:

```text
section-{sanitized section name}
```

Example: `"Hero Title"` becomes `section-hero-title`.

`sectionId(name)` is exported from `html_generator.js` and used by the cache and
the bundler so all three agree.

### Framework layer ids

`framework_layer.js` accepts:

| Form | Example | Meaning |
|------|---------|---------|
| Bare framework | `react` | one React layer with id `react` |
| Named | `react:hero` | React layer named `hero` |
| `layer_type` | `layer_type: 'angular'` | Angular layer |

`parseFrameworkId` returns `{ framework, name }` or `null`.
`normalizeFrameworkName` lowercases and accepts aliases. Only `react` and
`angular` are supported.

---

## Error policy

The codebase follows a mix of fail-fast and best-effort:

| Area | Policy |
|------|--------|
| Unknown `layer_type` | throws |
| `JSComponent` without `component_id` | throws |
| `Bundler.bundle_component(undefined)` | throws |
| `Loop` with `step: 0` | throws at construction |
| Unique constraint violation in `Tabel` | throws |
| Invalid encrypted packet shape | throws |
| Cache read/write | swallows errors and returns `[]` / warns |
| HTML generation during cache serialization | wrapped in `try/catch` |
| About-page generation | warns and continues |
| Trigger binding before element exists | marks pending, retries after navigation |
| API handler exception | 500 with an encrypted error packet |

This matters when debugging: a silent empty cache usually means a swallowed
filesystem or JSON error, not an empty cache by design.

---

## Where a change belongs

| Change | File(s) |
|--------|---------|
| New layer type | new file in `frontend/`, extend `BaseLayer`, add a case in `rocket.layer()`, add HTML mapping in `html_generator.js`, add types in `index.d.ts` |
| New page/object behavior | `page.js` or `object.js`; keep the cartesian conversion identical in both |
| New cache strategy | `component_cache.js`; update `bundler.js` and `rocket.render_page_payload*` if the payload shape changes |
| New backend primitive | new file in `backend/`, register a factory in `rocket.js`, document its action shape |
| New HTTP behavior | `backend/api_make.js` |
| New database operator | `database/query_engine.js` and the duplicate matcher in `database/tabel.js` |
| New auth flow | `auth/`, inject the query engine, update `rocket.auth` getter and `index.d.ts` |
| New CLI command | `cli/run.js` dispatch plus a module in `cli/` |
| New packet format | `cipher.js`; keep `unwrap` backward compatible |
| New documentation | `docs/` for users, `developer-reference/` for maintainers |

---

## Verified gaps

1. **`FrameworkLayer` is a `BaseLayer`, but `rocket.layer()` bypasses the
   `layer_type` switch when the id looks like a framework.** A config with
   `layer_id: 'react:hero', layer_type: 'image'` becomes a framework layer, not
   an image layer. The id wins.

2. **`trigger()` and `transition()` register under an unvalidated id.** Both do
   `this._triggers[config.trigger_id] = ...` / `this._transitions[config.transition_id] = ...`
   with no check. Omitting the id stores the object under the literal key
   `"undefined"`, so a second trigger without an id silently replaces the first,
   and the renderer only re-attaches the survivor.

3. **`Object`'s `set_transition()` only stores the transition.** It does not
   register it with the facade, so the transition is not discoverable through
   `crescent.get_transition()` unless it was created with
   `crescent.transition()`.

4. **`Responsive` is created but not applied by `RocketPage`.** Page scaling is
   implemented directly in `page._apply_scaling()` with a CSS transform.
   `Responsive.scale_object()` is never called by the page or renderer. See
   [04-frontend-model.md](04-frontend-model.md).
