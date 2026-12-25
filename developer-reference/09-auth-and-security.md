# Auth and Security

Crescent-JS ships password hashing, signed session cookies, user registration,
login lockout, OAuth code exchange, and an authenticated packet format used by
APIs, tunnels, and the encrypted file database.

Files:

- `code/src/phase1/auth/signup.js`
- `code/src/phase1/auth/login.js`
- `code/src/phase1/auth/oauth.js`
- `code/src/phase1/auth/password.js`
- `code/src/phase1/auth/cookie.js`
- `code/src/phase1/auth/db_schema.js`
- `code/src/phase1/cipher.js`

---

## 1. Threat model in one table

| Asset | Protection | Where |
|-------|------------|-------|
| Passwords | PBKDF2-SHA512, 100k iterations, 32-byte salt, 64-byte key | `password.js` |
| Password comparison | `crypto.timingSafeEqual` | `password.js` |
| Session token | HMAC-SHA256 over base64url JSON | `cookie.js` |
| Session cookie | `HttpOnly`, `SameSite=Lax`, optional `Secure` | `cookie.js` |
| API body | AES-256-GCM + gzip | `cipher.js` |
| Database file | AES-256-GCM | `cipher.js` + `file_manager.js` |
| Collection path | allowlist sanitization + base-path check | `file_manager.js` |
| Unique values | SHA-1 prefix filter | `tabel.js` |
| Login brute force | attempt counter + timed lock | `login.js` |

Not protected by default:

- transport (use HTTPS),
- secret management (default secret is public),
- CSRF tokens,
- rate limiting per IP,
- session revocation,
- OAuth `state` validation.

---

## 2. Password

File: `password.js`

Defaults:

| Setting | Value |
|---------|-------|
| `iterations` | `100000` |
| `key_length` | `64` bytes |
| `digest` | `'sha512'` |
| `salt_length` | `32` bytes |

### `hash(password)`

```js
{ hash: '<hex>', salt: '<hex>' }
```

Salt is `crypto.randomBytes(32).toString('hex')` (64 hex chars). The key is
`pbkdf2Sync(password, salt, 100000, 64, 'sha512')`.

### `verify(password, hash, salt)`

Recomputes the key and compares with `timingSafeEqual`. Length mismatch returns
`false`. Any exception returns `false`.

### `check_strength(password)`

Score out of 6:

| Condition | Points |
|-----------|--------|
| length >= 8 | 1 |
| length >= 12 | 1 |
| lowercase | 1 |
| uppercase | 1 |
| digit | 1 |
| non-alphanumeric | 1 |

| Score | Strength |
|-------|----------|
| 0-2 | `weak` |
| 3-4 | `medium` |
| 5-6 | `strong` |

### `generate_reset_token()`

32 random bytes as hex. There is no reset flow built in; the token is just a
random string.

---

## 3. User schema

File: `db_schema.js`

`user_schema`:

| Field | Rules |
|-------|-------|
| `_id` | string, required |
| `username` | string, required, 3-32 chars |
| `email` | string, required, email format |
| `password_hash` | string, required |
| `salt` | string, required |
| `created_at` | number, required |
| `updated_at` | number, required |
| `role` | string, default `'user'` |
| `email_verified` | boolean, default `false` |
| `oauth_providers` | array, default `[]` |
| `last_login` | number, default `null` |
| `locked` | boolean, default `false` |
| `login_attempts` | number, default `0` |

`session_schema` is defined but **not used** by `Login` or `Cookie`:

| Field | Rules |
|-------|-------|
| `_id` | string, required |
| `user_id` | string, required |
| `token` | string, required |
| `created_at` | number, required |
| `expires_at` | number, required |
| `ip` | string, default `null` |
| `user_agent` | string, default `null` |

`validate_user(doc)` checks required fields, primitive types, min/max length,
and email format. `apply_defaults(doc)` fills defaults for missing fields.

---

## 4. Signup

File: `signup.js`

```js
const signup = crescent.auth.signup();
const result = await signup.register('Ada', 'ada@example.com', 'S3cret!pass');
```

Flow:

1. Trim username, trim and lowercase email.
2. Reject empty username/email/password.
3. Reject `weak` passwords.
4. Reject a username that matches case-insensitively.
5. Reject an email that already exists (exact, already lowercased).
6. Hash the password.
7. Build the user with `_id = crypto.randomBytes(16).toString('hex')`.
8. Apply schema defaults.
9. Validate against the schema.
10. Insert through the query engine.
11. Return the saved user with `password_hash` and `salt` removed.

Response:

```js
{
  success: true,
  user: { _id, username, email, role, ... },
  verification_required: false
}
```

Failures return `{ success: false, error, ... }` and never throw for normal
validation problems.

`require_email_verification` is stored on the instance but no email is sent. It
is only echoed in the response.

---

## 5. Login

File: `login.js`

```js
const login = crescent.auth.login();
const result = await login.authenticate('Ada', 'S3cret!pass');
```

Flow:

1. `findOne(collection, { username })` — **exact, case-sensitive**.
2. If locked and `locked_until` has passed, clear the lock and reset attempts.
3. If locked and not expired, return "Account locked".
4. Verify the password.
5. On failure, increment `login_attempts`; at `max_attempts` (default 5), set
   `locked: true` and `locked_until = now + lock_duration` (default 15 minutes).
6. On success, reset attempts, set `last_login`, create a token.
7. Return the user without secrets plus `token` and `set_cookie`.

Response:

```js
{
  success: true,
  user: { ... },
  token: '<base64url payload>.<hmac>',
  set_cookie: 'crescent_session=...; Max-Age=86400; Path=/; HttpOnly; SameSite=lax'
}
```

Other methods:

| Method | Behavior |
|--------|----------|
| `verify_session(token)` | `cookie.verify_token` |
| `get_user_from_token(token)` | verifies, then loads by `session.user_id` |
| `logout()` | returns `{ success: true, clear_cookie }` |

`logout()` does not invalidate the token server-side. The token remains valid
until `exp`.

---

## 6. Cookie

File: `cookie.js`

Defaults:

| Setting | Value |
|---------|-------|
| `secret` | `'crescent-default-secret'` |
| `cookie_name` | `'crescent_session'` |
| `max_age` | `86400000` ms (24 hours) |
| `http_only` | `true` |
| `secure` | `false` |
| `same_site` | `'lax'` |
| `domain` | `null` |
| `path` | `'/'` |

### Token format

```text
<base64url(JSON payload)>.<base64url(HMAC-SHA256(payload))>
```

Payload:

```json
{
  "user_id": "hex",
  "iat": 1234567890,
  "exp": 1234567890,
  "jti": "32 hex chars"
}
```

### Verification

1. Split on `.`; require both parts.
2. Recompute the HMAC.
3. Compare with `timingSafeEqual`; length mismatch fails.
4. Parse the payload.
5. Reject when `exp` is in the past.

Any error returns `null`.

### Headers

`set_cookie_header(token)`:

```text
name=token; Max-Age=<seconds>; Domain=...; Path=/; Secure; HttpOnly; SameSite=lax
```

`clear_cookie_header()`:

```text
name=; Max-Age=0; Domain=...; Path=/
```

`parse_cookies(header)` splits on `;` then on the first `=`. Values containing
`=` are truncated because it destructures only two parts.

`get_session(header)` reads the configured cookie and verifies it.

---

## 7. OAuth

File: `oauth.js`

```js
const oauth = crescent.auth.oauth({
  providers: {
    github: {
      client_id: '...',
      client_secret: '...',
      authorize_url: 'https://github.com/login/oauth/authorize',
      token_url: 'https://github.com/login/oauth/access_token',
      user_info_url: 'https://api.github.com/user',
      scope: 'read:user user:email',
      redirect_uri: 'https://app.example.com/auth/github/callback'
    }
  }
});
```

| Method | Behavior |
|--------|----------|
| `add_provider(name, config)` | stores provider config |
| `get_authorize_url(name, state?)` | builds the authorize URL; random state when omitted |
| `exchange_code(name, code)` | POST form to `token_url`, parse JSON |
| `get_user_info(name, access_token)` | GET with `Authorization: Bearer` |
| `authenticate(name, code)` | exchange, fetch profile, find or create user |

`authenticate()`:

- Looks for an existing user with `oauth_providers` containing the provider and
  a matching email.
- Existing -> updates `last_login`, returns `{ success, user, is_new: false }`.
- New -> inserts a user with `password_hash: null`, `salt: null`,
  `oauth_providers: [provider]`, `oauth_ids: { provider: id }`.
- Any error is returned as `{ success: false, error }`.

`state` is generated but not stored or validated on callback. The caller must
implement CSRF protection for the OAuth round trip.

---

## 8. Cipher and packet format

File: `cipher.js`

### Constants

| Name | Value |
|------|-------|
| `ALGORITHM` | `'aes-256-gcm'` |
| `IV_LENGTH` | `16` bytes |
| `TAG_LENGTH` | `16` bytes (declared, not used directly) |
| KDF salt | `'crescent-js-salt'` |
| KDF iterations | `100000` |
| Key length | `32` bytes |

### Key derivation

Current: `pbkdf2Sync(secret, 'crescent-js-salt', 100000, 32, 'sha256')`.

Legacy: `sha256(secret)`.

`decrypt()` tries the current key first, then the legacy key. This provides
backward compatibility without a version byte.

### `encrypt(data, secret)`

```text
<iv hex>:<tag hex>:<ciphertext hex>
```

- `iv` is 16 random bytes.
- `tag` is the GCM auth tag.
- `ciphertext` is hex, not base64.

### `decrypt(packet, secret)`

1. Split on `:`; require exactly 3 parts.
2. Decode `iv` and `tag`.
3. Try the current KDF, then the legacy KDF.
4. Throw the last error if both fail.

### `compress(data)`

`gzipSync(Buffer.from(data, 'utf8')).toString('base64')`.

### `decompress(data)`

`gunzipSync(Buffer.from(data, 'base64')).toString('utf8')`.

### `prepare(data, secret)`

1. `isJSON(data)` decides the type. Objects and arrays are JSON; strings that
   parse as JSON are JSON; everything else is raw.
2. Serialize JSON with `JSON.stringify` when needed.
3. gzip + base64 the payload.
4. Prefix with `{"type":"json"}` or `{"type":"raw"}` plus `|`.
5. Encrypt the whole string.

Result:

```text
iv:tag:ciphertext
```

### `unwrap(packet, secret)`

1. Decrypt.
2. Split at the first `|`.
3. Parse the metadata JSON.
4. gunzip the remainder.
5. `JSON.parse` when `type === 'json'`; otherwise return the string.

### `isJSON(data)`

- objects -> `true`,
- strings -> `true` when `JSON.parse` succeeds,
- otherwise `false`.

---

## 9. End-to-end auth example

```js
const api = crescent.api_make({ api_id: 'auth', port: 3000, secret: process.env.SECRET });
const signup = crescent.auth.signup();
const login = crescent.auth.login();

api.add_endpoint('POST', '/signup', async (req, res) => {
  const { username, email, password } = req.body;
  const result = await signup.register(username, email, password);
  res.writeHead(result.success ? 200 : 400, { 'Content-Type': 'application/octet-stream' });
  res.end(crescent.compress(result, process.env.SECRET));
});

api.add_endpoint('POST', '/login', async (req, res) => {
  const { username, password } = req.body;
  const result = await login.authenticate(username, password);
  const headers = { 'Content-Type': 'application/octet-stream' };
  if (result.set_cookie) headers['Set-Cookie'] = result.set_cookie;
  res.writeHead(result.success ? 200 : 401, headers);
  res.end(crescent.compress(result, process.env.SECRET));
});

api.add_endpoint('GET', '/me', (req, res) => {
  const session = crescent.auth.cookie.get_session(req.headers.cookie);
  const user = session ? login.get_user_from_token(
    crescent.auth.cookie.parse_cookies(req.headers.cookie).crescent_session
  ) : null;
  res.writeHead(200, { 'Content-Type': 'application/octet-stream' });
  res.end(crescent.compress({ user }, process.env.SECRET));
});
```

---

## Verified gaps

1. **The default secret is public.** `'crescent-default-secret'` is used by
   `ApiMake`, `ApiCall`, `EncryptedTunnel`, `FileManager`, and `Cookie` when no
   secret is supplied. Any deployment that forgets to set one is effectively
   unencrypted against anyone who reads the source.

2. **Login is case-sensitive; signup is case-insensitive.** Signup rejects
   `Alice` when `alice` exists, but login for `Alice` queries
   `{ username: 'Alice' }` exactly. A user who registered with mixed case must
   type the same case forever.

3. **`session_schema` is dead code.** No session document is written. Sessions
   live only in the signed cookie, so they cannot be listed or revoked.

4. **Logout does not revoke the token.** It only returns a clearing header. A
   copied token remains valid until `exp`.

5. **Cookie parsing truncates values containing `=`.** `pair.trim().split('=')`
   keeps only the first two segments. Base64url tokens do not contain `=`, so
   this works for Crescent tokens, but it is fragile for other cookies.

6. **OAuth state is not validated.** `get_authorize_url()` generates a random
   `state`, but `authenticate()` never receives or checks it. OAuth CSRF is the
   caller's responsibility.

7. **OAuth-created users bypass schema validation.** They are inserted with
   `password_hash: null` and `salt: null`, which the schema marks required.
   `validate_user()` is never called on the OAuth path.

8. **`OAuth.exchange_code()` ignores `url.search`.** It sends only
   `url.pathname`, so a token endpoint with required query parameters loses
   them.

9. **The packet has no algorithm/version marker.** `decrypt()` distinguishes
   current from legacy keys by trial and error. Adding a third KDF later will
   make every failed decrypt try all keys, and there is no way to signal which
   one succeeded.

10. **GCM IV length is 16 bytes, not the 12 bytes recommended for GCM.** It works
    with Node's implementation, but 12 is the standard size and is safer for
    interoperability.

11. **`isJSON()` treats the string `"123"` and `"true"` as JSON.** `prepare()`
    will store them with `type: "json"` and `unwrap()` will return a number or
    boolean, not the original string. Round-tripping a numeric string changes
    its type.
