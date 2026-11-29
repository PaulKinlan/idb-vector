# Core API, Validation & Consistency Contract

This document covers the core `VectorDB` class exported from [`index.js`](../index.js), its schema-ownership model, candidate query API, strict input/magnitude validation contract, and single-transaction read semantics.

For optional memory/storage accelerators, see [Packed Snapshots, Side-Store & Geometry](snapshots-and-side-store.md). For the repository landing page, see [README.md](../README.md).

## `VectorDB` API

```javascript
import { VectorDB } from "idb-vector";
```

### Initialization

```javascript
const db = new VectorDB({
  dbName: "vectorDB",    // optional, default "vectorDB"
  objectStore: "vectors", // optional, default "vectors"
  vectorPath: "embedding", // required top-level property name
});
```

- **`vectorPath`** must be a non-empty string naming **one top-level property** of the stored records, and the value at that property must be a JavaScript `Array`.
  - A dotted name such as `"nested.vector"` is refused at construction with a `TypeError`, because this library reads `record[vectorPath]` literally and does not resolve an IndexedDB key path. Flatten the field before inserting (`{ vector: [...] }`), or write through the [`objectStore`](#connection-lifecycle-and-escape-hatch) escape hatch yourself.
  - `"__proto__"` is refused at construction with a `TypeError` for the same safety boundary: property access on a plain record hits the prototype accessor instead of an own value, so a stored vector could never be read back reliably.
- **Schema ownership**: `VectorDB` opens an existing database at its own version (`indexedDB.open(dbName)`) and **never** creates, migrates, or upgrades an existing schema.
  - If `dbName` does not exist yet, it is created at version `1` with `objectStore` (`{ autoIncrement: true }`) and a non-unique index on `vectorPath`.
  - If `dbName` already exists without `objectStore`, operations reject with an `Error` listing the existing store names (`db.objectStoreNames`).

### Inserting Data

`insert(object, key?)` validates the record and vector, copies the record into a null-prototype snapshot, and returns a `Promise` resolving to the inserted key.

```javascript
const key1 = await db.insert({
  embedding: [1, 2, 3],
  text: "ASDASINDASDASZd",
});
const key2 = await db.insert({
  embedding: [2, 3, 4],
  text: "GTFSDGRG",
});
const key3 = await db.insert({
  embedding: [73, -213, 3],
  text: "hYTRTERFR",
});
```

- Pass an optional second `key` argument when using an out-of-line key object store (`store.add(record, key)`).
- Vectors are **not** normalized on write; Float64 JavaScript number precision is preserved.
- Writes resolve only after the IndexedDB transaction fires `complete`, not merely on request `success`, so an aborted transaction rejects instead of falsely acknowledging persistence.

### Updating Data

`update(key, object)` updates an existing record and resolves after transaction completion.

```javascript
await db.update(key2, {
  embedding: [2, 3, 4],
  text: "UPDATED",
});
```

- `key` must not be `null` or `undefined`.
- For caller-owned object stores with an in-line `keyPath`, `update()` verifies the record carries the matching key (`indexedDB.cmp`) before calling `store.put(record)`; for out-of-line key stores it calls `store.put(record, key)`.

### Deleting Data

`delete(key)` removes the entry for `key` and resolves after transaction completion.

```javascript
await db.delete(key3);
```

### Querying Data (`query`)

`query(queryVector, options?)` performs an exact full-store scan and returns a `Promise` resolving to up to `limit` results (`{ object, key, similarity }`) ordered by descending cosine similarity.

```javascript
console.log(
  await db.query([1, 2, 3], {
    limit: 20,
    threshold: 0.5, // optional cosine similarity cutoff in [-1, 1]
  })
);
```

- **`limit`** must be a positive safe integer. Omitting options — or passing `{}`, as in `query([1, 0], {})` — means `limit: 10`, never "no limit".
- **`threshold`** (cosine similarity in `[-1, 1]`, default none) keeps only records whose similarity is `>= threshold`, applied **before** top-`k` truncation. Omit `threshold` for no cutoff; an explicit `null` is refused.
- **`query()` options are a strict allow-list** (`limit`, `threshold`). Any unsupported option rejects with a `TypeError`; passing `index`, `range`, or `predicate` directs you to [`queryCandidates()`](#candidate-queries-querycandidates).

### Connection Lifecycle and Escape Hatch

- **`await db.close()`** is idempotent and releases the instance's IndexedDB connection (even while `open()` is still pending) so you can cleanly delete the database. Further operations on a closed instance reject with `DOMException(..., "InvalidStateError")`.
- **External upgrades (`versionchange`)**: when another connection upgrades the database version, this instance closes its connection automatically on `versionchange`; construct a new `VectorDB` instance to open the new version.
- **`db.objectStore`** (getter) returns the configured object store name as an escape hatch when accessing IndexedDB directly.

---

## Contract and Validation

`insert()`, `update()`, and `query()` (along with `queryCandidates()`, `querySideStore()`, and `snapshot.query()`) refuse invalid input **before** opening a transaction, so a refused call writes or scans nothing.

- **Synchronous write snapshot & prototype safety:** Write paths read `record[vectorPath]` exactly once, copy it to a plain `Array`, validate it, and copy the remaining own enumerable string properties onto a null-prototype record in the same synchronous block. A caller who mutates the record or uses an accessor getter during the call cannot persist unvalidated values, and an own `"__proto__"` data field survives structured cloning without prototype pollution.
- **Error types:** Invalid arguments reject with a `TypeError` (bad vector, `vectorPath`, record shape, or unsupported option) or a `RangeError` (non-positive/non-integer `limit` or `threshold` outside `[-1, 1]`), and every error message names the value at fault.
- **Vectors:** Must be a JavaScript `Array` (not a `TypedArray`) with at least one coordinate, every coordinate a finite number, and at least one coordinate nonzero. Empty, zero, `NaN`, and `Infinity` vectors are refused because cosine similarity against a zero vector is `NaN`, and a stored `NaN` score used to rank ahead of real matches.
- **Float64 magnitude bounds (`idb-vector-utq`, `idb-vector-1d3`, `idb-vector-aya`):** Cosine similarity is scale-invariant, but the arithmetic that computes it is not:
  - **Overflow:** Squaring coordinates overflows `Float64` when any coordinate exceeds `~1.34e154` (`sqrt(Number.MAX_VALUE)`). The L2 norm becomes `Infinity`, every cosine score collapses to `0`, and an unscoreable query would return insertion order as if it were a ranking. `query()`, `queryCandidates()`, `querySideStore()`, and `snapshot.query()` refuse overflowing queries with a `TypeError` naming the magnitude before opening a transaction; `insert()` and `update()` enforce the same bound on stored vectors. Normalize large vectors first.
  - **Underflow:** A non-zero vector whose coordinates are all below `~2.2e-162` (the square root of the smallest `Float64` subnormal) has squared coordinates that underflow to `0`. `insert()`, `update()`, and all query entry points refuse these vectors before opening a transaction rather than letting division by zero produce `Infinity` scores and blame healthy records.
- **Options allow-list (`idb-vector-5a8`):** Entry points validate option keys against explicit per-method allow-lists (inspecting enumerable keys along the prototype chain and rejecting own `"__proto__"` keys). `query()` accepts only `limit` and `threshold` and **refuses any other option by name** — `query(vector, { predicate: fn })` throws a `TypeError` rather than returning an unfiltered ranking that looks filtered. When the refused key is `index`, `range`, or `predicate`, the error directs callers to `queryCandidates()`.
- **Dimensions & invalid stored vectors:** Every vector in one object store must have the same length as the query vector. A record whose vector is present at `vectorPath` with another length (or non-array / non-finite / zero / overflowing value) makes `query()` **reject and name that record's key**; it is never silently skipped. Fix or `delete()` the offending record, then query again.
- **Missing vectors:** A record with no own property at `vectorPath` is skipped (not part of the corpus at all), matching the rule an IndexedDB index applies to a missing key path.
- **Cross-connection & legacy records:** Records written by another IndexedDB connection or an older version of this package are held to the same contract at query time, and a query encountering an invalid stored record rejects naming its primary key.

---

## Candidate Queries (`queryCandidates`)

`query()` always scans the whole object store. When you already maintain metadata indexes on your own schema, `queryCandidates()` returns an exact top-`k` over the candidate set those indexes select, and discloses exactly what it read:

```javascript
// Your schema, your upgrade transaction: this library never creates or migrates an index.
const caller = await new Promise((resolve, reject) => {
  const request = indexedDB.open("my-app", 2);
  request.onupgradeneeded = () => {
    const store = request.result.createObjectStore("docs", { keyPath: "id" });
    store.createIndex("category", "category");
    store.createIndex("tenant_category", ["tenant", "category"]); // compound: lexicographic prefix
  };
  request.onsuccess = () => resolve(request.result);
});
caller.close();

const db = new VectorDB({ dbName: "my-app", objectStore: "docs", vectorPath: "embedding" });
const { results, info } = await db.queryCandidates(queryVector, {
  limit: 10,
  threshold: 0.5, // optional, in [-1, 1]
  index: "category", // optional: an IDBIndex on your store
  range: IDBKeyRange.only("news"), // optional: an IDBKeyRange on that index (or store keys)
  predicate: (record) => record.published === true, // optional: JS check, applied before ranking
});
```

Example `info` returned alongside `results`:

```javascript
{
  mode: "index", // "index" | "store-range" | "full-scan"
  index: "category",
  range: { lower: "news", upper: "news", lowerOpen: false, upperOpen: false },
  predicate: true,
  threshold: 0.5,
  candidateSetComplete: false,
  recordsRead: 41,
  recordsScored: 38,
  fullScanRequired: false,
  reason: null,
  limit: 10,
}
```

### Rules & Guarantees

- **Caller-owned indexes & ranges:** The library opens your database at its own version and never upgrades it; a missing `index` rejects listing the store's available index names rather than falling back to a silent scan. (A database that does not exist yet is still created at version 1 with the store and vector index.)
- **`range` without `index`:** Selects a range of the store's own primary keys (`mode: "store-range"`).
- **Missing indexed fields & `multiEntry` indexes:** A record without a value at the indexed field is absent from that IndexedDB index and therefore not a candidate; omit `index` and use `predicate` when such records must be evaluated. A `multiEntry` index is refused with a `TypeError` because it visits one record once per matching array element and would rank the same record multiple times.
- **`predicate` and `threshold` run before top-`k` truncation:**
  - `predicate` filters candidates **before** ranking so it cannot lose an eligible match hidden behind higher-scoring ineligible rows.
  - `threshold` (in `[-1, 1]`, omitting for none; `null` refused) filters **before** truncation to `limit`, so `results.length < limit` always means fewer than `limit` eligible matches existed in the candidate set.
- **`info` diagnostics & exactness scope:**
  - `info.recordsScored` counts eligible records that passed `predicate` and `threshold` and were ranked (`results.length === Math.min(limit, recordsScored)`).
  - `info.recordsRead === 0` means the candidate spec matched nothing; `recordsRead > 0` with `recordsScored === 0` means candidates existed and none were eligible.
  - `info.candidateSetComplete` is `true` only when every record in the store was a candidate (making `results` the **exact global eligible top-`k`**). In `"index"` or `"store-range"` mode it is `false`: results are exact only **within the records that spec read**.
  - `info.fullScanRequired` reports the cost side (`true` when neither `index` nor `range` narrowed the read, in which case `info.reason` explains why).
- **Deterministic tie-breaking:** Records with equal similarity retain read order — store primary key order for full scans or store ranges, index cursor order for index scans — so truncation to `limit` is deterministic for a given store and spec.

---

## Read Strategy: Cursor Scan & Hoisted Query Norm

`query()` and `queryCandidates()` read with a cursor over the object store or candidate index inside a single `readonly` transaction:

- **Single snapshot isolation:** Every query runs in the one transaction it opened, so the whole query sees a consistent point-in-time view; a concurrent writer on another connection cannot tear the read. A query is not a live subscription — run a new query to observe subsequent writes.
- **One implementation of the rules:** Both paths share `#rank()`, applying consistent per-record checks (skip records without own `vectorPath`, check predicate before scoring, reject malformed or wrong-dimension stored vectors by key, apply threshold before truncation).
- **Hoisted query vector norm:** The query vector's L2 magnitude is computed once per query rather than once per record. The per-record dot product and norm arithmetic remain identical, so scores stay bit-for-bit identical while eliminating millions of redundant operations at `100k × 128`.

---

## Limitations & Scope

`idb-vector` is a lightweight wrapper over IndexedDB and serves as a starting point for browser-local vector search, especially for applications that already manage an IndexedDB schema. It does not bundle automatic background indexing, distributed sharding, or built-in ANN/HNSW traversal (see [Architecture Research](../research/architecture.md) for trade-offs, and [Optional Acceleration](snapshots-and-side-store.md) for opt-in packed snapshots, int8 side-store reranking, and whitening).
