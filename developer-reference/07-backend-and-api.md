# Backend and API

The backend is a set of small classes registered on the singleton, plus one HTTP
server class. There is no router framework, no template engine, and no process
manager.

Files: `code/src/phase1/backend/`

---

## 1. Backend primitives

### RocketFunction

File: `functions.js`

```js
const fn = crescent.function({
  function_id: 'greet',
  params: ['name'],
  body: (name) => `Hello ${name}`
});
fn.call('Ada'); // 'Hello Ada'
```

| Member | Behavior |
|--------|----------|
| `call(...args)` | invokes `body`; returns `undefined` when disabled |
| `set_enabled(bool)` | toggles execution |
| `get_params()` | returns the params array |
| `set_body(fn)` | replaces the body |

Registered in `_functions[function_id]`.

### Conditional

File: `conditionals.js`

```js
crescent.conditional({
  conditional_id: 'is-admin',
  if: { check: () => user.role === 'admin', actions: [ ... ] },
  else_if: [{ check: () => user.role === 'staff', actions: [ ... ] }],
  else: { actions: [ ... ] }
});
```

`evaluate()`:

1. returns `null` when disabled,
2. evaluates `if`, then each `else_if`, then `else`,
3. returns `'if'`, `'else_if'`, or `'else'`.

Checks may be:

- a function -> called,
- an object with `evaluate()` -> called,
- anything else -> `Boolean(value)`.

Actions may be:

| Action | Behavior |
|--------|----------|
| function | called with no arguments |
| `{ type: 'set_property', target, property, value }` | `target.set_property(...)` |
| `{ type: 'call_function', function, args }` | `function(...args)` |

Unknown actions are ignored.

Methods: `set_if(check, actions)`, `add_else_if(check, actions)`,
`set_else(actions)`.

### Loop

File: `loops.js`

```js
const loop = crescent.loop({
  loop_id: 'rows',
  loop_type: 'for_in',
  iterable: rows,
  actions: [ (row) => row.id ]
});
loop.run();
```

| Field | Meaning |
|-------|---------|
| `loop_type` | `'for'`, `'while'`, or `'for_in'` |
| `start`, `end`, `step` | numeric `for` bounds; `step: 0` throws |
| `condition` | function or value for `while` |
| `iterable` | array for `for_in` |
| `actions` | functions or action objects |

`run()` returns an array of per-iteration results. `while` has a hard safety cap
of 10,000 iterations. `_executeActions()` returns the single action result when
there is one action, otherwise an array. `get_results()` returns the last run.

Action objects support `set_property` and `call_function`, same as
`Conditional`.

### RocketBoolean

File: `boolean.js`

```js
crescent.boolean({ boolean_id: 'b', value1: true, value2: false, operator: 'XOR' });
```

Operators: `AND`, `OR`, `NOT`, `XOR`, `NAND`, `NOR`. Unknown operators fall back
to `AND`.

`_resolve(value)`:

- function -> `Boolean(value())`,
- object with `evaluate()` -> `Boolean(value.evaluate())`,
- anything else -> the value as-is.

`NOT` only uses `value1`.

### Collect

File: `collect.js`

Collects values from layers, objects, or pages.

```js
const collect = crescent.collect({
  collect_id: 'form',
  sources: [inputLayer, object, page],
  transform: (data) => data,
  validate: (data) => Boolean(data)
});
collect.collect();
collect.get_data();
```

`collect()`:

- calls `source.get_value()` and keys by `layer_id`, then `object_id`,
- calls `source.get_values()` and keys by `page_id`,
- applies `transform` if provided,
- throws when `validate` returns false.

`send(url, options)` compresses the collected data and POSTs it. In a browser it
uses `pako` when available and falls back to base64; in Node it uses
`cipher.prepare()`.

Methods: `get_data()`, `add_source(source)`, `set_transform(fn)`,
`set_validate(fn)`.

### ApiCall

File: `api_call.js`

```js
const call = crescent.api_call({
  api_call_id: 'fetch-user',
  url: 'https://example.com/user/1',
  method: 'GET',
  headers: {},
  body: null,
  timeout: 30000,
  secret: 'shared-secret'
});
const data = await call.call();
```

Behavior:

- uses `https` for `https:` URLs, otherwise `http`,
- sends `Content-Type: application/json`,
- for `POST`/`PUT`/`PATCH` with a body, writes `prepare(body, secret)`,
- unwraps the response with `unwrap(data, secret)`,
- falls back to the raw response when unwrap fails,
- rejects on network error or timeout.

Methods: `call()`, `get_response()`, `get_error()`.

`ApiCall` is **not** registered in a registry. `crescent.api_call()` returns the
instance directly.

### EncryptedTunnel

File: `tunnel.js`

```js
const tunnel = crescent.tunnel({ tunnel_id: 'main', secret: 'shared' });
const packet = tunnel.send({ hello: 'world' });
tunnel.receive(packet); // { hello: 'world' }
```

| Member | Behavior |
|--------|----------|
| `send(data, options)` | `cipher.prepare(data, secret)` |
| `receive(packet, options)` | `cipher.unwrap`, raw string fallback |
| `sendAsTunnel` | alias of `send` |
| `handshake(remote, secret)` | `{ tunnel_id, secret_id, status }` |
| `close()` | marks closed and stops the optional server |
| `is_open()` | `!closed` |

If `port` is configured, the constructor starts an HTTP listener that receives a
packet body and responds with the unwrapped payload as text. The listener is
created immediately, not on `open()`.

`crescent.tunnel(config)` reuses the singleton when `config.tunnel_id` matches
the existing tunnel; otherwise it replaces it.

---

## 2. HTTP server: `api_make`

File: `api_make.js`

```js
const api = crescent.api_make({
  api_id: 'main',
  port: 3000,
  host: 'localhost',
  cors: true,
  secret: 'shared-secret'
});

api.use((req, res, next) => {
  req.started = Date.now();
  next();
});

api.add_endpoint('GET', '/users/:id', (req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/octet-stream' });
  res.end(crescent.compress({ id: req.params.id }, 'shared-secret'));
});

await api.start();
```

### Constructor fields

| Field | Default |
|-------|---------|
| `api_id` | required for registry |
| `port` | `3000` |
| `host` | `'localhost'` |
| `endpoints` | `[]` |
| `cors` | `true` |
| `secret` | `'crescent-default-secret'` |
| `_server` | `null` |
| `_middleware` | `[]` |

### Methods

| Method | Behavior |
|--------|----------|
| `add_endpoint(method, path, handler)` | uppercases method, appends |
| `use(middleware)` | appends middleware |
| `start()` | creates and listens; resolves `{ port, host }` |
| `stop()` | closes the server |

### Request pipeline

```mermaid
flowchart TD
    A["request"] --> B{"cors enabled?"}
    B -->|yes| C["set CORS headers"]
    C --> D{"OPTIONS?"}
    D -->|yes| E["204 end"]
    D -->|no| F["collect body"]
    B -->|no| F
    F --> G["unwrap(body, secret)"]
    G -->|ok| H["req.body = parsed"]
    G -->|fail| I["JSON.parse(body)"]
    I -->|ok| H
    I -->|fail| J["req.body = raw string"]
    H --> K["middleware chain"]
    J --> K
    K --> L["_route"]
    L --> M{"method + path match?"}
    M -->|yes| N["handler(req, res)"]
    M -->|no| O["404 encrypted"]
    N -->|throws| P["500 encrypted"]
```

### Routing details

- Path normalization strips trailing slashes, except for `/`.
- Segment counts must match exactly.
- `:name` segments match anything and are `decodeURIComponent`-decoded into
  `req.params`.
- Query parameters become `req.query`.
- The first matching endpoint wins; registration order matters.
- There is no wildcard, optional segment, or regex route support.

### Body handling

The server always attempts `unwrap()` first. This means:

- a Crescent packet body arrives as parsed JSON or a string,
- a plain JSON body arrives as parsed JSON after the fallback,
- anything else arrives as a raw string.

A GET request with no body sets `req.body = {}`.

### Responses

The server does not encode handler output. Handlers must set status and headers
and call `res.end()` themselves.

Built-in error responses are encrypted:

```js
res.writeHead(500, { 'Content-Type': 'application/octet-stream' });
res.end(prepare({ error: 'Internal Server Error' }, this.secret));
```

The 404 path is the same shape with `{ error: 'Not Found' }`.

### Lifecycle

`start()` returns a promise. `server.on('error', reject)` means a port conflict
rejects rather than crashing. `stop()` resolves even when the server was never
started.

---

## 3. How the pieces fit together

```mermaid
flowchart LR
    Client["Browser / service"] -->|"encrypted packet"| Api["api_make server"]
    Api -->|"req.body"| Handler["endpoint handler"]
    Handler -->|"crescent.function()"| Fn["RocketFunction"]
    Handler -->|"crescent.conditional()"| Cond["Conditional"]
    Handler -->|"crescent.loop()"| Loop["Loop"]
    Handler -->|"crescent.collect()"| Collect["Collect"]
    Handler -->|"crescent.db"| DB["DatabaseSyntax"]
    Handler -->|"crescent.auth"| Auth["Signup / Login / OAuth"]
    Handler -->|"crescent.api_call()"| Call["ApiCall"]
    Call -->|"outbound"| Remote["External API"]
    Handler -->|"crescent.compress()"| Cipher["cipher.prepare"]
    Cipher -->|"response"| Client
```

Backend primitives are plain objects. They do not know about HTTP and do not
run automatically. The application calls them from endpoint handlers or from
startup code.

---

## Verified gaps

1. **`Trigger` calls `api_call.execute()`, but `ApiCall` exposes `call()`.**
   The `{ type: 'api_call' }` action never runs. Either the action contract or
   `ApiCall` needs an `execute` alias.

2. **`Trigger` has no `collect` or `call_function` action types.** Both exist in
   `Conditional` and `Loop` but not in triggers, so the frontend cannot run them
   from an event.

3. **`ApiMake.start()` does not return the server instance.** It resolves
   `{ port, host }`. Code that wants the raw `http.Server` must read
   `api._server`.

4. **Middleware errors are not caught.** A throwing middleware bypasses the
   endpoint `try/catch` and can crash the request handling path.

5. **CORS with `origin: '*'` and `credentials: true` is allowed.** Browsers
   reject that combination, but the server will still emit it if configured.

6. **`ApiCall` always sends a Crescent packet body for write methods.** It does
   not offer a plain JSON mode. A third-party API that expects JSON receives an
   `iv:tag:ciphertext` string.

7. **`EncryptedTunnel`'s optional server starts listening in the constructor.**
   There is no explicit `listen()`/`open()` step and no error handler on the
   listener, so a port conflict emits an unhandled `error` event.
