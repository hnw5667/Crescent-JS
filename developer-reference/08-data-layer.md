# Data Layer

Crescent-JS has two independent storage systems:

1. **`crescent.db`** — a document/collection API backed by encrypted JSON files.
2. **`crescent.table` / `crescent.tabel`** — a user-configured table system with
   columns, unique constraints, sharding, copies, and hidden folders.

They share a base directory but use different file layouts. They do not share
query code: `QueryEngine` and `Tabel` each implement their own matcher.

---

## 1. FileManager

File: `code/src/phase1/database/file_manager.js`

### Construction

```js
new FileManager(baseDir?, secret?)
```

Defaults:

| Setting | Value |
|---------|-------|
| `base_dir` | `./crescent_data` from `process.cwd()` |
| `secret` | `'crescent-default-secret'` |

### Path rules

`_sanitize(collection)` keeps only `[A-Za-z0-9_-]` and replaces everything else
with `_`. It then resolves `<base_dir>/<safe>.json` and throws
`Invalid collection name: path traversal detected` if the result escapes the
base directory. `_filePath(collection)` builds that path, and the actual file is
the path plus `.enc`:

```text
./crescent_data/users.json.enc
```

### API

| Method | Behavior |
|--------|----------|
| `read_collection(name)` | decrypt + parse; `[]` if missing; warns and returns `[]` on corruption |
| `write_collection(name, data)` | encrypt + write pretty JSON; returns `true` |
| `delete_collection(name)` | unlink; returns boolean |
| `list_collections()` | strips `.json.enc` / `.enc` suffixes |
| `collection_exists(name)` | file existence |
| `lock(name)` | async spin lock every 10 ms |
| `unlock(name)` | clears the in-memory lock |

### Important behavior

- Every write rewrites the whole collection file.
- Files are encrypted with `cipher.encrypt()` (AES-256-GCM), not compressed.
- `lock()` / `unlock()` exist but `QueryEngine` never calls them. Concurrent
  writers can lose updates.
- A corrupt file is treated as empty and will be overwritten by the next write.
  There is no automatic backup.

---

## 2. QueryEngine

File: `query_engine.js`

A thin, synchronous document store over `FileManager`.

| Method | Behavior |
|--------|----------|
| `find(collection, query)` | array of matches; empty query returns all |
| `findOne(collection, query)` | first match or `null` |
| `insert(collection, doc)` | adds `_id`, `_created`, `_updated`, returns the stored doc |
| `update(collection, query, updates)` | merges updates, stamps `_updated`, returns count |
| `delete(collection, query)` | removes matches, returns count |
| `count(collection, query)` | match count |
| `sort(collection, query, field, order)` | `'asc'` or `'desc'` |
| `limit(collection, query, n)` | first `n` matches |

`_id` format: `Date.now().toString(36) + random base36`.

### Supported operators

| Operator | Meaning |
|----------|---------|
| `$eq` | strict equality |
| `$ne` | strict inequality |
| `$gt`, `$gte`, `$lt`, `$lte` | comparison |
| `$in` | value is in the operand array |
| `$nin` | value is not in the operand array |
| `$contains` | string includes, or array includes |
| `$regex` | `new RegExp(operand).test(value)` |
| `$exists` | property is defined / undefined |

Guards:

- `$regex` operands longer than 100 characters are rejected (ReDoS mitigation).
- A non-string value never matches `$regex`.
- An unknown operator is ignored, which means the condition passes.

Direct equality is used when the condition is not a plain object.

`QueryEngine` has no field projection, joins, transactions, or indexes.
Every query reads and parses the whole file.

---

## 3. DatabaseSyntax

File: `syntax.js`

The public `crescent.db` object. It delegates to `QueryEngine`.

| Method | Delegates to |
|--------|--------------|
| `create(collection, schema?)` | writes an empty array; `schema` is ignored |
| `drop(collection)` | `FileManager.delete_collection` |
| `insert`, `insert_many` | `QueryEngine.insert` |
| `find`, `find_one`, `find_by_id` | `QueryEngine` |
| `update`, `update_one` | `QueryEngine.update` |
| `delete`, `delete_one` | `QueryEngine.delete` |
| `count` | `QueryEngine.count` |
| `sort`, `limit` | `QueryEngine` |
| `list_collections` | `FileManager.list_collections` |
| `exists` | `FileManager.collection_exists` |

`create()` does **not** validate or store the schema. It only creates an empty
collection file.

`update_one()` and `delete_one()` are implemented by filtering the first match
and delegating, not by a dedicated engine path.

---

## 4. LiveSearch

File: `live_search.js`

| Method | Behavior |
|--------|----------|
| `build_index(collection, field)` | lowercase value -> array of docs |
| `invalidate(collection, field?)` | drop one index, or all for the collection |
| `search(collection, field, term)` | substring match on index keys; rebuilds if the count changed |
| `fuzzy_search(collection, term, options)` | substring or Levenshtein similarity |
| `watch(collection, callback)` | register a change listener |
| `notify(collection, event, data)` | invalidate indexes and call listeners |

`fuzzy_search` options:

| Option | Default | Meaning |
|--------|---------|---------|
| `threshold` | `0.6` | minimum similarity |
| `fields` | `null` (all fields) | fields to scan |

The similarity rule is:

```text
levenshtein(value, term) / max(lengths) <= 1 - threshold
```

`notify()` is **not** called automatically by writes. The application must call
`crescent.liveSearch.notify(...)` after a write for watchers to fire and indexes
to invalidate.

---

## 5. Tabel system

File: `code/src/phase1/database/tabel.js`

### Concepts

- A **table** has a name, optional columns, `max_cells`, `copies`,
  `unique_columns`, and a hidden flag.
- A table lives in one folder: `.tabel_<name>` (hidden, default) or
  `tabel_<name>` (visible).
- Rows are stored in `part_0.json`, `part_1.json`, ... inside that folder.
- `meta.json` stores the configuration.
- Each row is a plain object with `_id`, `_created`, `_hash`, and user columns.

### Creating a table

```js
const users = crescent.table({
  table_name: 'users',
  columns: ['email', 'name'],
  max_cells: 1000,
  copies: 2,
  unique_columns: ['email']
});
```

`max_cells` behavior:

- If `columns` is defined, `max_cells` counts cells (`rows * columns`).
- If not, it counts non-underscore keys per row.
- Default `1000`.
- `max_rows_per_file` is accepted as an alternative and multiplied by the
  column count.

`copies` is clamped to at least 1. `unique_columns` accepts `unique_columns`,
`uniqueColumns`, or `unique`.

### Folder naming

`sanitize` keeps `[A-Za-z0-9_-]`. The prefix is chosen by `hidden`:

```text
.tabel_users   (hidden, default)
tabel_users    (visible)
```

On Windows, `attrib +h` / `attrib -h` is applied.

### API

| Method | Behavior |
|--------|----------|
| `insert(row)` | validates columns, checks unique constraints, adds meta, writes to target part |
| `find(query)` | all rows across parts filtered by `_match` |
| `findOne(query)` | first match |
| `findById(id)` | `findOne({_id: id})` |
| `update(query, updates)` | updates all matches, checks unique changes, returns count |
| `delete(query)` | removes matches across parts, returns count |
| `count(query)` | match count |
| `all()` | every row |
| `info()` | config + part/row/cell counts |
| `drop()` | removes the folder |
| `_setHidden(bool)` | renames the folder and updates `meta.json` |

### Sharding

`_targetPartForInsert(row)`:

1. If no part exists, use `part_0.json`.
2. Read the last part's cell count.
3. If adding this row would exceed `max_cells`, create the next part.
4. If the last part is already at or over `max_cells`, create the next part.
5. Otherwise append to the last part.

The split is **lazy**: the part that crosses the limit is not split
retroactively; the next insert goes to a new file.

`copies > 1` writes `part_N.copy1.json`, `part_N.copy2.json`, and so on. Reads
only use `part_N.json`; copies are not used for failover.

### Unique constraints

`_isUniqueViaHash(column, value)`:

1. SHA-1 the new value -> 40 hex chars -> 160-bit binary string.
2. Collect rows that define the column.
3. For each bit from 0 to 159, keep only rows whose hash bit matches.
4. If the candidate set becomes empty, the value is unique.
5. If all 160 bits match, compare full hashes; equal means duplicate.

This is a bit-by-bit prefix filter, not a hash table. It re-hashes every
candidate at every bit, so it is `O(rows * 160)` per check.

`insert()` validates all `unique_columns`. `update()` checks uniqueness only
when a unique column's value changes, and compares against other rows.

### Matching

`Tabel._match()` supports the same operators as `QueryEngine._match()`:
`$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$contains`,
`$regex`, `$exists`.

### TabelManager

`crescent.tabelManager` / `crescent.tabels` / `crescent.tables`.

| Method | Behavior |
|--------|----------|
| `createTable(config)` | throws if the table exists |
| `create(config)` | alias |
| `getTable(name)` | loads `meta.json` and reconstructs the table |
| `table(config)` | get by string, get by existing name, or create |
| `exists(name)` | folder scan |
| `listTables()` | array of metadata |
| `dropTable(name)` | drops and forgets |
| `show()` / `hide()` | rename all hidden/visible folders |
| `handleCLI(args)` | `--show`, `--hide`, `--list` |

`exists()` scans the filesystem every call. The `_tables` Map is only a cache.

### CLI

```bash
crescent tabels --show
crescent tabels --hide
crescent tabels --list
```

Aliases: `tables`, `tabel`, `table`.

---

## 6. Which store should I use?

| Need | Use |
|------|-----|
| Simple documents, arbitrary shape, encrypted at rest | `crescent.db` |
| Fixed columns, uniqueness, sharding, visible folder toggle | `crescent.table` |
| Full-text-ish search over a collection | `crescent.liveSearch` |
| Auth users and sessions | `crescent.auth` over `crescent.db` |

The auth system uses `crescent.db` (`users` collection by default), not Tabel.

---

## Verified gaps

1. **`FileManager.lock()` / `unlock()` are never used.** `QueryEngine` performs
   read-modify-write without a lock. Two concurrent inserts can lose one.

2. **`DatabaseSyntax.create(collection, schema)` ignores the schema.** The
   parameter is accepted but not validated, stored, or applied.

3. **`Tabel` copies are write-only.** `copies > 1` duplicates each part file, but
   `_partFiles()` only reads `part_N.json`. There is no read failover or repair.

4. **`Tabel` unique checks are expensive and case-sensitive.** They re-hash every
   candidate for every one of 160 bits. `"A"` and `"a"` are different values.

5. **`update()` in `QueryEngine` always writes the collection**, even when no
   document matched. This rewrites and re-encrypts the file on a no-op.

6. **`LiveSearch.watch()` does not observe writes automatically.**
   `QueryEngine.insert/update/delete` never call `notify()`. A watcher only fires
   when application code calls `notify()` explicitly.

7. **`Tabel.getTable()` can return a stale cached instance.** If another process
   renames the folder (`--show` / `--hide`), the in-memory instance keeps its old
   `_folderPath` until the process restarts.

8. **`Tabel.insert()` does not verify that `_id` is unique.** `_id` defaults to a
   timestamp + random string, but a caller-supplied duplicate is accepted.
