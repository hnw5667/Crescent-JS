# CLI, Tooling, Tests, and Release

This document covers everything outside the runtime: the command line, the
standalone app builder, the test suites, TypeScript definitions, the version
scripts, and the documentation website.

---

## 1. CLI

Entry files:

- `code/src/cli/bin.js` — executable shim, `require('./run.js')`.
- `code/src/cli/run.js` — argument dispatch.
- `code/src/cli/app_build.js` — `app-build` implementation.

`package.json` maps the `crescent` binary to `src/cli/bin.js`.

### Commands

| Command | Behavior |
|---------|----------|
| `crescent run <app.js> [port]` | sets `PORT` and `CRESCENT_RUN`, requires the app |
| `crescent build <app.js> [outDir]` | builds JS-First components |
| `crescent app-build` | interactive folder-to-zip builder |
| `crescent tabels --show` | rename `.tabel_*` to `tabel_*` |
| `crescent tabels --hide` | rename `tabel_*` to `.tabel_*` |
| `crescent tabels --list` | list tables |
| `crescent tables`, `tabel`, `table` | aliases for `tabels` |
| `app_build`, `app:build`, `app build` | aliases for `app-build` |

### Port resolution

```text
argv[2] > process.env.PORT > 3000
```

The value must be an integer from 1 to 65535. Invalid values exit with code 1.

### Exit codes

| Situation | Code |
|-----------|------|
| Success | `0` |
| Bad usage, missing file, invalid port, build failure, app load failure | `1` |

`run` does not watch files or restart. Use an external supervisor for
development reloads.

---

## 2. `crescent build`

Covered in detail in [03-request-and-render-flow.md](03-request-and-render-flow.md)
and [05-js-first.md](05-js-first.md). Summary:

1. Require the app file with a fresh require cache.
2. Collect `crescent._components`.
3. Fall back to inspecting module exports if the registry is empty.
4. Deduplicate by id.
5. Enable the component cache.
6. Build with `Bundler`.
7. Write `bundle.json`, `html/`, `js/`, and `about-webpage.txt`.

The build does **not** bundle vendor code, transpile TypeScript, minify, or copy
assets. It is an HTML/JSON generator for JS-First components.

---

## 3. `crescent app-build`

File: `app_build.js`

### What it actually does

1. Prompt for a folder.
2. Prompt for a main `.js` entry.
3. Prompt for an app name.
4. Prompt for a logo (optional).
5. Detect the host OS and show Windows, macOS, and Linux as targets.
6. Prompt for one or more targets (`1,3` or `all`).
7. Copy **every file** in the folder once per target into a zip.
8. Add per-target `app.manifest.json`, `launch.bat` / `launch.ps1` /
   `launch.sh`, and `README.md`.
9. Add a top-level `manifest.json` and `README.md`.
10. Write `<SanitizedAppName>-standalone.zip` into the source folder.

### ZIP implementation

Pure Node, no dependencies:

- CRC32 table,
- DOS date/time conversion,
- STORE (method 0) and DEFLATE (method 8) via `zlib.deflateRawSync`,
- local file headers, central directory, end-of-central-directory record.

Output exclusions:

- the output zip itself,
- any `*-standalone.zip` already in the folder or nested below it.

### Manifest shape

```json
{
  "appName": "My App",
  "appNameSafe": "My-App",
  "version": "2.7.0",
  "builder": "tauri",
  "platform": "windows",
  "hostPlatform": "win32",
  "main": "main.js",
  "logo": "logo.png",
  "buildAt": "ISO-8601",
  "targets": ["windows", "linux"],
  "host": { "platform": "win32", "type": "Windows_NT", "arch": "x64", "release": "..." }
}
```

### What it does not do

- It does not create `src-tauri/`.
- It does not create `tauri.conf.json`.
- It does not run `cargo`, `tauri`, or any build tool.
- It does not produce a native executable.
- It does not install Node in the output.

The output is a portable folder plus a launcher that runs `node <main>`. The
`builder: "tauri"` label is metadata only.

### Exports

`buildApp`, `runInteractive`, `cliMain`, `detectHost`, `TARGETS`,
`sanitizeAppName`, `collectFilesRecursive`, `createZip`.

`buildApp(options)` is programmatic and skips prompts. Required options:
`folderPath`, `mainFile`, `appName`, `targets`. Optional: `logoPath`,
`outZip`.

---

## 4. Tests

Entry: `code/test/phase1/test_all.js`

The runner spawns each suite as a child process with `stdio: 'inherit'` and
counts failures.

| Suite | File | Covers |
|-------|------|--------|
| Compression | `test_compression.js` | `compress` / `decompress`, packet round trips |
| Encrypted Tunnels | `test_encryption_tunnel.js` | `EncryptedTunnel.send/receive`, handshake, close |
| Component Cache | `frontend/test_component_cache.js` | enable/disable, store, resolve, reuse, update, payloads |
| CLI | `test_cli.js` | real `crescent run`, real server, encrypted response |
| TypeScript Compatibility | `test_typescript.js` | `tsc --noEmit` against `index.d.ts` |
| TypeScript Backend | `../backend/test_backend.js` | db, auth, api, compression, tunnels, functions |
| TypeScript Frontend | `../browser/test_browser.js` | real browser render |

Additional suites not in `test_all.js`:

| File | Covers |
|------|--------|
| `test_tabel.js` | Tabel insert, unique, shard, copies, hidden folders |
| `test_js_first.js` | component, HTML generation, hydration |
| `frontend/test_framework_layers.js` | FrameworkLayer validation, fit, overflow |
| `frontend/test_framework_render_smoke.js` | render smoke test |
| `test/backend/test_backend.js` | standalone backend harness |
| `test/browser/test_browser.js` | browser bundle and framework app |

### npm scripts

| Script | Command |
|--------|---------|
| `npm test` | `node test/phase1/test_all.js` |
| `npm run test:phase1` | same |
| `npm run test:typescript` | `node test/phase1/test_typescript.js` |
| `npm run test:backend` | `node test/backend/test_backend.js` |
| `npm run test:browser` | `node test/browser/test_browser.js` |
| `npm run prepublishOnly` | full Phase 1 suite |

`prepublishOnly` means `npm publish` blocks on the suite.

### Browser test harness

`code/test/browser/` builds a bundle with the real framework modules, exposes
`window.crescent = crescent`, serves a page, and runs assertions in a real
browser. It is the only place that assigns the global the renderer and triggers
expect.

`code/test/browser/framework/` contains the framework-layer app, a DOM dump, and
a separate build/bundle path.

### Test conventions

Suites use a small local `test(name, fn)` helper that logs `[PASS]` / `[FAIL]`
and increments counters. They do not use Jest, Mocha, or Vitest. A suite exits
non-zero when any case fails.

---

## 5. TypeScript

`code/index.d.ts` declares the public API in a `declare namespace rocket` block
and exports the singleton.

The definitions cover:

- sizes, points, cartesian ranges, scaling ratios,
- layer configs and concrete layer classes,
- object, page, transition, trigger, responsive,
- JS-First components, sections, bundles,
- backend primitives,
- database, Tabel, auth, cipher, tunnel,
- CLI-facing types where relevant.

`tsconfig` checks are driven by:

- `code/test/typescript/fixture.ts` + `tsconfig.json`,
- `code/test/backend/tsconfig.json`,
- `code/test/browser/tsconfig.json`.

`package.json` points `"types"` at `index.d.ts`.

When adding a public method, update both the implementation and `index.d.ts`.
`test_typescript.js` runs `tsc --noEmit` so a mismatch fails the suite.

---

## 6. Version state and release

### `tasks/version.yaml`

Human-maintained YAML-like file. Each block:

```yaml
Version: 2.7.0
Status: Testing
Date-of-Deploy: Unreleased
Features: ...
```

Status vocabulary: `Planning`, `Development`, `Testing`, `Deploying`,
`Deployed`, `Reverted`.

### `tasks/tasks.yaml`

Each task:

```yaml
TaskID: 10035
Task Status: Testing
Task: ...
```

### `scripts/update-version.mjs`

Usage:

```bash
node scripts/update-version.mjs 2.7.0
```

Behavior:

1. Read `tasks/version.yaml`.
2. For the block whose `Version:` matches the argument, rewrite `Status:` to
   `Deployed` and rewrite `Date-of-Deploy:` / `Data-OF-Deploy:` to today
   (`en-GB`, `dd/mm/yyyy`).
3. Read `tasks/tasks.yaml` and replace **every** `Task Status: Development`,
   `Testing`, `Planning`, and `Deploying` with `Deployed`.
4. Write both files.

This is a blunt stamp: it does not limit the task update to the tasks belonging
to the released version.

### Missing `update.sh`

`AGENT.md` describes an `update.sh` that should:

1. update the framework,
2. push the framework from `code/`,
3. return to the repository root,
4. push the documentation,
5. edit the version file with the deployed status and date.

No `update.sh` exists in the repository. The only implemented piece is
`scripts/update-version.mjs`. Releasing currently requires manual steps.

### Suggested manual release sequence

```bash
# 1. Verify
cd code
npm test

# 2. Bump version in every hardcoded place
#    - code/package.json
#    - bundler.bundle_all()
#    - app_build manifests
#    - docs / website badges

# 3. Commit and tag
git add -A
git commit -m "chore: release vX.Y.Z"
git tag vX.Y.Z
git push origin main --tags

# 4. Publish the package
cd code
npm publish

# 5. Stamp the release state
cd ..
node scripts/update-version.mjs X.Y.Z
git add tasks
git commit -m "chore: mark vX.Y.Z deployed"
git push
```

This sequence is a description of the pieces that exist, not a script that is
checked in.

---

## 7. Documentation website

Location: `website/`

Stack: Next.js app router, TypeScript, Tailwind, static export to `out/`.

Important facts:

- Each docs page is a hand-written TSX file under
  `website/src/app/docs/<slug>/page.tsx`.
- The sidebar order comes from `website/src/lib/docs-nav.ts`.
- Markdown files in `docs/` are **not** rendered automatically. They are the
  source material for a human or agent to port into a TSX page.
- The site is deployed by `.github/workflows/deploy.yml` on every push to
  `main`:
  1. `npm ci` in `website/`,
  2. `npm run build`,
  3. upload `website/out`,
  4. deploy with GitHub Pages.
- There is no Vercel workflow in the repository.

Adding a docs page therefore requires:

1. create `website/src/app/docs/<slug>/page.tsx`,
2. add an entry to `docs-nav.ts`,
3. optionally add a matching `docs/<slug>.md`,
4. run the website build,
5. push to `main` to deploy.

---

## 8. Release checklist

- [ ] Version bumped in `code/package.json`.
- [ ] `Bundler.bundle_all()` version string updated.
- [ ] `app_build` manifest version strings updated.
- [ ] `docs/` updated for user-facing changes.
- [ ] `developer-reference/` updated for architectural changes.
- [ ] Website TSX pages updated if the change is user-facing.
- [ ] `npm test` passes in `code/`.
- [ ] `npm run test:typescript` passes.
- [ ] `tasks/tasks.yaml` reflects the real task statuses.
- [ ] `tasks/version.yaml` status and date updated.
- [ ] Package published or release tagged.
- [ ] Website deployed.

---

## Verified gaps

1. **`AGENT.md` requires `update.sh`, but it does not exist.** The documented
   one-command release is not implemented.

2. **`scripts/update-version.mjs` marks every task as `Deployed`.** It does not
   scope the change to the version being released. A task still in `Planning`
   becomes `Deployed` after any release stamp.

3. **Version strings are duplicated.** `package.json`, `Bundler.bundle_all()`,
   and both `app_build` manifests each contain `2.7.0`. `update-version.mjs`
   does not touch any of them.

4. **`app-build` is not a Tauri build.** Its header comment and manifest claim
   Tauri, but no Tauri project or binary is produced. The output runs
   `node <main>`.

5. **The website is not generated from `docs/`.** Editing `docs/*.md` alone does
   not change the live site. The TSX page must be edited separately.

6. **`test_all.js` does not run every test file.** `test_tabel.js`,
   `test_js_first.js`, `test_framework_layers.js`, and
   `test_framework_render_smoke.js` exist but are not in the suite list. They
   must be run manually or added to the runner.

7. **The deploy workflow only deploys the website.** It does not publish the npm
   package or create a GitHub release.
