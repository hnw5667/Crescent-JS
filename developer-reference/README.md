# Crescent-JS Developer Reference

This folder explains how the Crescent-JS codebase is put together and how a
running application moves through it. It is written for maintainers and AI
agents who have to change the framework without guessing.

The reference describes **what the code actually does**, not only what the
public docs say. Where the docs, file headers, or comments disagree with the
implementation, the difference is called out under a **Verified gaps** heading.

- Verified against: `code/package.json` version `2.7.0`
- Source root: `code/src`
- Runtime entry: `code/src/rocket.js`
- Package entry: `require('crescent-js')`

---

## Read in this order

| # | File | What it answers |
|---|------|-----------------|
| 1 | [01-overview.md](01-overview.md) | What the framework is, the page/object/layer model, and the package layout. |
| 2 | [02-architecture.md](02-architecture.md) | How the subsystems connect, the singleton wiring, and the dependency graph. |
| 3 | [03-request-and-render-flow.md](03-request-and-render-flow.md) | What happens from app startup to pixels in a browser. |
| 4 | [04-frontend-model.md](04-frontend-model.md) | Pages, objects, layers, coordinates, scaling, transitions, triggers, renderer. |
| 5 | [05-js-first.md](05-js-first.md) | `crescent.component()`, build-time HTML, hydration, and the about generator. |
| 6 | [06-component-cache.md](06-component-cache.md) | Cache file format, the tracker folder, and re-use versus update decisions. |
| 7 | [07-backend-and-api.md](07-backend-and-api.md) | Functions, conditionals, loops, booleans, collect, HTTP APIs, outbound calls, tunnels. |
| 8 | [08-data-layer.md](08-data-layer.md) | `crescent.db`, the query engine, encrypted collections, and the Tabel system. |
| 9 | [09-auth-and-security.md](09-auth-and-security.md) | Signup, login, cookies, OAuth, password hashing, cipher, and packet formats. |
| 10 | [10-cli-tooling-tests-release.md](10-cli-tooling-tests-release.md) | CLI commands, app-build, tests, TypeScript types, release scripts, docs site. |
| 11 | [11-module-map.md](11-module-map.md) | Every source file: exports, dependencies, consumers, and role. |

---

## The one-paragraph version

Crescent-JS is a CommonJS package with one runtime dependency graph rooted at
`src/rocket.js`. That file constructs a singleton `Rocket` object, which owns
registries for pages, objects, layers, components, backend primitives, and API
servers, plus single instances of the renderer, file manager, query engine,
live search, Tabel manager, password helper, and cookie helper. Frontend code is
a declarative tree of `Page -> Object -> Layer`. Each node renders itself with
DOM APIs. The renderer mounts a page and scales it with a CSS transform.
Separately, the JS-First path turns `component()` definitions into deterministic
HTML at build time and hydrates that HTML in the browser. Backend code is a set
of small callable classes, an `api_make()` HTTP server, and an encrypted packet
format shared by `cipher`, APIs, tunnels, and the file database.

---

## Conventions used in the docs

- **File Comment** — every source file is *supposed* to start with a comment
  that states what the file does and the part it plays in the framework.
  `AGENT.md` makes this a rule. As of `2.7.0`, `phase1/cipher.js` and
  `phase1/frontend/renderer.js` are the two files that do not comply — they
  begin directly with code.
- **Code Block Comment** — each meaningful block inside a file carries an ID
  (for example `CB-01`) and explains what the block does. The end of the file
  maps the block IDs back into the whole file. This convention is also only
  partially applied in the current source; most files use plain explanatory
  comments without IDs.
- **Singleton** — `require('crescent-js')` returns the already-created `rocket`
  object, not the `Rocket` class. The class is available as
  `require('crescent-js').Rocket`.
- **Design size** — the width/height a page or object declares. The browser may
  display it at a different size through scaling.

---

## Fast facts

| Item | Value |
|------|-------|
| Package name | `crescent-js` |
| Version in source | `2.7.0` |
| Module system | CommonJS (`require` / `module.exports`) |
| Runtime dependencies | none (`"dependencies": {}`) |
| Dev dependencies | `typescript`, `react`, `react-dom`, `@angular/core` |
| Node entry | `code/src/rocket.js` |
| CLI binary | `code/src/cli/bin.js` -> `code/src/cli/run.js` |
| Type definitions | `code/index.d.ts` |
| Test entry | `code/test/phase1/test_all.js` |
| Default data folder | `./crescent_data` relative to the process working directory |
| Default build folder | `./crescent_build` |
| Default API port | `3000` (or `PORT`) |
| Default cipher secret | `crescent-default-secret` |

---

## How to verify a statement in this reference

Every claim here can be checked against source:

1. Open the file named in the relevant section.
2. Search for the method or constant name.
3. Compare the documented signature with the implementation.

The module map in [11-module-map.md](11-module-map.md) lists the exact file for
each subsystem. If a change makes a statement here false, update this folder in
the same change as the code.
