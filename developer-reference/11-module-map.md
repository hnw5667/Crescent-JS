# Module Map

Every source file in `code/src`, with its exports, direct dependencies, and the
code that consumes it. Use this as the index when tracing a behavior.

Path prefix: `code/src/`

---

## Root

| File | Exports | Requires | Consumed by |
|------|---------|----------|-------------|
| `rocket.js` | singleton `rocket`, `Rocket`, `parseFrameworkId` | every frontend, backend, database, and auth module; `cipher` | app code, `cli/run.js`, tests, `index.d.ts` consumers |
| `cipher.js` | `encrypt`, `decrypt`, `compress`, `decompress`, `prepare`, `unwrap`, `isJSON` | Node `crypto`, `zlib` | `file_manager`, `api_make`, `api_call`, `tunnel`, `rocket` |

### `rocket.js` in one line

Constructs the singleton, owns every registry, and is the only module that
imports across all subsystems.

---

## CLI

| File | Exports | Requires | Consumed by |
|------|---------|----------|-------------|
| `cli/bin.js` | none (side effect) | `./run.js` | npm `bin` |
| `cli/run.js` | none (runs `main()`) | `fs`, `path`, `./app_build`, `../phase1/database/tabel`, `../rocket`, `../phase1/frontend/bundler`, `../phase1/frontend/component_cache` | `bin.js`, tests |
| `cli/app_build.js` | `buildApp`, `runInteractive`, `cliMain`, `detectHost`, `TARGETS`, `sanitizeAppName`, `collectFilesRecursive`, `createZip` | `fs`, `path`, `os`, `zlib`, `readline` | `run.js` |

`run.js` is a dispatcher, not a library. Requiring it executes `main()`.

---

## Frontend

| File | Exports | Requires | Consumed by |
|------|---------|----------|-------------|
| `frontend/base_layer.js` | `BaseLayer` | none | `image_layer`, `shape_layer`, `text_layer`, `input_layer`, `framework_layer` |
| `frontend/image_layer.js` | `ImageLayer` | `base_layer` | `rocket.layer()` |
| `frontend/shape_layer.js` | `ShapeLayer` | `base_layer` | `rocket.layer()` |
| `frontend/text_layer.js` | `TextLayer` | `base_layer` | `rocket.layer()` |
| `frontend/input_layer.js` | `InputLayer` | `base_layer` | `rocket.layer()`, `collect` sources |
| `frontend/framework_layer.js` | `FrameworkLayer`, `ReactLayer`, `AngularLayer`, `SUPPORTED_FRAMEWORKS`, `parseFrameworkId`, `normalizeFrameworkName`, `validateFrameworkConfig`, `isFrameworkId` | `base_layer` | `rocket.layer()` |
| `frontend/object.js` | `RocketObject` | none (accepts any layer-shaped object) | `rocket.object()`, `page`, `bundler`, `component_cache` |
| `frontend/page.js` | `RocketPage` | none (accepts any object-shaped value) | `rocket.page()`, `renderer`, `bundler` |
| `frontend/renderer.js` | `RocketRenderer` | none at load; lazily `fs` and `xmldom` inside `render_full_page()` | `rocket` |
| `frontend/transition.js` | `Transition` | none | `rocket.transition()`, `object.set_transition()` |
| `frontend/trigger.js` | `Trigger` | none (reads `window.crescent`) | `rocket.trigger()`, `renderer.navigate()` |
| `frontend/responsive.js` | `Responsive` | none | `rocket.responsive()` (not used by pages) |
| `frontend/js_component.js` | `JSComponent` | `html_generator` | `rocket.component()`, `bundler`, `component_cache` |
| `frontend/html_generator.js` | helpers listed below | none (pure string helpers; touches `document` only when called in a browser) | `js_component`, `bundler`, `component_cache`, `rocket` |
| `frontend/bundler.js` | `Bundler` | `fs`, `path`, `html_generator`, optional `about_generator` | `rocket.bundler()`, `cli/run.js` |
| `frontend/component_cache.js` | `ComponentCache` | `fs`, `path`, `html_generator` (lazy) | `rocket.component_cache()`, `bundler`, `cli/run.js` |
| `frontend/about_generator.js` | `generateAboutWebpageText`, `writeAboutWebpage`, `FRONTEND_DIR` | `fs`, `path` | `bundler`, `rocket` |

### `html_generator.js` exports

`sanitizeSectionName`, `sectionId`, `parseColour`, `parseOpacity`,
`parseRoundedCorners`, `parseRotate`, `escapeHtml`, `layerToStyle`,
`styleObjectToString`, `normalizeSections`, `normalizeSectionForHTML`,
`generateSectionHTML`, `generateComponentHTML`, `generatePageHTML`,
`applyBuiltInCSS`, `createElement`, `hydrate`, `calculatePolygonPoints`.

### Frontend dependency order

```text
require edges (who loads whom):

base_layer
  used by: image_layer, shape_layer, text_layer, input_layer, framework_layer

html_generator
  used by: js_component, bundler, component_cache (lazily, inside methods)

about_generator
  used by: bundler (inside try/catch; a missing module is tolerated)

no local require edges:
object, page, renderer, transition, trigger, responsive
  these receive already-constructed collaborators and are wired by rocket.js
```

`object.js`, `page.js`, and `renderer.js` deliberately avoid importing each
other. A `RocketObject` is just a value stored in `page.objects`; a `RocketPage`
is just a value registered with the renderer. That is why the facade, not the
modules, owns composition.

No frontend file requires `rocket.js`.

---

## Backend

| File | Exports | Requires | Consumed by |
|------|---------|----------|-------------|
| `backend/functions.js` | `RocketFunction` | none | `rocket.function()` |
| `backend/conditionals.js` | `Conditional` | none | `rocket.conditional()` |
| `backend/loops.js` | `Loop` | none | `rocket.loop()` |
| `backend/boolean.js` | `RocketBoolean` | none | `rocket.boolean()` |
| `backend/collect.js` | `Collect` | none at module load; uses `pako`/`fetch` when present | `rocket.collect()` |
| `backend/api_make.js` | `ApiMake` | `http`, `../cipher` | `rocket.api_make()` |
| `backend/api_call.js` | `ApiCall` | `http`, `https`, `../cipher` | `rocket.api_call()`, trigger action (intended) |
| `backend/tunnel.js` | `EncryptedTunnel`, `createTunnel` | `http`, `crypto`, `../cipher` | `rocket.tunnel()` |

`createTunnel(config)` is a factory that returns `new EncryptedTunnel(config)`.

### Backend dependency order

```text
cipher
  -> api_make
  -> api_call
  -> tunnel

functions / conditionals / loops / boolean / collect  (independent)
```

---

## Database

| File | Exports | Requires | Consumed by |
|------|---------|----------|-------------|
| `database/file_manager.js` | `FileManager` | `fs`, `path`, `../cipher` | `rocket`, `query_engine`, `tabel` (base dir only) |
| `database/query_engine.js` | `QueryEngine` | none (receives a file manager) | `rocket`, `syntax`, `live_search`, auth handlers |
| `database/syntax.js` | `DatabaseSyntax` | none (receives a query engine) | `rocket.db` |
| `database/live_search.js` | `LiveSearch` | none (receives a query engine) | `rocket.liveSearch` |
| `database/tabel.js` | `Tabel`, `TabelManager`, plus folder helpers | `fs`, `path`, `crypto` | `rocket.table*`, `cli/run.js` |

### Database dependency order

```text
file_manager -> query_engine -> syntax
                             -> live_search
                             -> auth/signup, auth/login, auth/oauth

tabel  (independent of query_engine)
```

`Tabel` takes a base directory, not a `FileManager`. It does not use the
encrypted collection format.

---

## Auth

| File | Exports | Requires | Consumed by |
|------|---------|----------|-------------|
| `auth/password.js` | `Password` | `crypto` | `rocket`, `signup`, `login` |
| `auth/cookie.js` | `Cookie` | `crypto` | `rocket`, `login` |
| `auth/db_schema.js` | `DBSchema` | none | `signup` |
| `auth/signup.js` | `Signup` | `crypto`, `./password`, `./db_schema` | `rocket.auth.signup()` |
| `auth/login.js` | `Login` | `./password`, `./cookie` | `rocket.auth.login()` |
| `auth/oauth.js` | `OAuth` | `crypto`, `https`, `http` | `rocket.auth.oauth()` |

### Auth dependency order

```text
password -> signup
         -> login
cookie   -> login

db_schema -> signup

query_engine (injected) -> signup / login / oauth
```

No auth file imports `rocket.js` or the database module directly.

---

## Non-source files that matter

| File | Role |
|------|------|
| `code/package.json` | name, version, `main`, `bin`, `types`, scripts, files, dev deps |
| `code/index.d.ts` | TypeScript surface for the singleton and all classes |
| `code/about-webpage.txt` | generated copy of the latest about-page text |
| `code/test/phase1/test_all.js` | main test runner |
| `code/test/phase1/test_cli.js` | real CLI + server integration |
| `code/test/phase1/test_compression.js` | compression suite |
| `code/test/phase1/test_encryption_tunnel.js` | tunnel suite |
| `code/test/phase1/frontend/test_component_cache.js` | cache suite |
| `code/test/phase1/test_tabel.js` | Tabel suite |
| `code/test/phase1/test_js_first.js` | JS-First suite |
| `code/test/phase1/test_typescript.js` | `tsc --noEmit` |
| `code/test/backend/test_backend.js` | backend harness |
| `code/test/browser/test_browser.js` | real browser render |
| `code/test/browser/build.js` | assigns `window.crescent` |
| `code/test/browser/framework/*` | framework-layer browser app |
| `tasks/version.yaml` | release state |
| `tasks/tasks.yaml` | task state |
| `scripts/update-version.mjs` | release stamping |
| `.github/workflows/deploy.yml` | website deploy |
| `website/src/lib/docs-nav.ts` | docs sidebar |
| `website/src/app/docs/**/page.tsx` | hand-written docs pages |

---

## Trace recipes

### "Where does `crescent.page()` go?"

```text
rocket.page()
  -> new RocketPage(config, this._renderer)          page.js
  -> this._pages[page_id] = page
  -> this._renderer.register_page(page)              renderer.js
```

### "Where does a page become pixels?"

```text
renderer.navigate(page_id)
  -> page.render()                                   page.js
     -> object.render()                              object.js
        -> layer.render()                            *_layer.js
  -> append to root or container
  -> page._apply_scaling()                           page.js
  -> trigger.tryAttach()                             trigger.js
```

### "Where does a component become HTML?"

```text
crescent.component(config)
  -> new JSComponent(config)                         js_component.js
  -> rocket._components[component_id]

crescent.generate_html(comp)
  -> html_generator.generateComponentHTML(comp)      html_generator.js
     -> normalizeSections
     -> generateSectionHTML per section
```

### "Where does a request body get decrypted?"

```text
api_make.start()
  -> http.createServer callback                      api_make.js
  -> Buffer.concat(chunks)
  -> cipher.unwrap(body, secret)                     cipher.js
     -> decrypt
     -> decompress
     -> JSON.parse when type is json
```

### "Where does a component get reused?"

```text
rocket.render_page_payload(page)
  -> component_cache.build_page_payload(page)        component_cache.js
     -> resolve_component per object
        -> get_cached(id)
        -> compare modified_at vs stored_at
        -> 'normal' | 'update' | 'reuse'
```

### "Where does a table write a row?"

```text
crescent.table(config)
  -> TabelManager.table / createTable                tabel.js
  -> new Tabel(manager, config)

table.insert(row)
  -> column validation
  -> _checkUnique -> _isUniqueViaHash
  -> _targetPartForInsert -> shard decision
  -> _readPart / push / _writePart (+ copies)
```

---

## Rules for adding a file

1. Put it in the correct `phase1/` subfolder.
2. Start with a File Comment: what it does and its role.
3. Use Code Block Comments with IDs; end with a mapping of the IDs.
4. Require only files at or below its layer (see
   [02-architecture.md](02-architecture.md)).
5. Register it in `rocket.js` if it is part of the public API.
6. Add it to `index.d.ts` if it is public.
7. Add a row to this module map.
8. Add or update a test and run `npm test`.
