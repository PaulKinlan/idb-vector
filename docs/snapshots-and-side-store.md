# Optional Acceleration: Packed Snapshots, Side-Store & Geometry

None of the APIs in this guide alter default [`VectorDB.query()`](api-and-contract.md#querying-data-query) or `queryCandidates()`. Each is strictly opt-in for specific workload profiles.

---

## Optional Packed Snapshots (`createSnapshot`)

Default `query()` scans IndexedDB on every call and sees writes from other connections. For repeated unfiltered queries on a deliberately frozen corpus, `createSnapshot({ maxBytes })` packs numeric-key Float64 vectors into contiguous in-memory blocks within an explicit byte budget:

```javascript
// Supply your application's available packed-buffer budget; this is an example, not a limit.
const snapshot = await db.createSnapshot({ maxBytes: 128 * 1024 * 1024 });
console.log(snapshot.diagnostic); // coordinate-variance screen, with limitations

const { mode, results, skipped } = await snapshot.query([1, 2, 3], { limit: 20 });
// results contain { key, similarity }, NOT document objects; mode is "snapshot" or "live".

await snapshot.refresh(); // explicitly include intervening writes/deletes
snapshot.close(); // release packed buffers
```

### Contract & Behavior

- **Strict option allow-lists on both sides:** `createSnapshot()` accepts only `maxBytes` (a nonnegative safe integer), and `snapshot.query()` accepts only `limit` (a positive safe integer defaulting to `10`). Passing an unsupported key on either side is refused with a `TypeError` naming the supported options rather than silently dropped — for example, `snapshot.query(v, { threshold: 0.5 })` rejects instead of returning an unfiltered ranking.
- **Query validation & result shape:** `snapshot.query()` validates query coordinates and Float64 scoring magnitude bounds (`assertScoreableQuery`) before reading, and returns `{ mode, results, skipped }`. Results contain `{ key, similarity }` (not full document records).
- **Budget eviction & live fallback:** Over budget (`memory-budget`), array-buffer allocation failure (`allocation-failed`), or encountering unsupported keys/vectors (`unsupported-key-or-vector`) evicts the entire packed cache and switches `mode` to `"live"` without truncating valid records.
  - Inspect `snapshot.mode`, `snapshot.reason`, `snapshot.bytes`, `snapshot.diagnostic`, and `snapshot.formatVersion` (`1`).
  - Only finite numeric IndexedDB keys and dense finite numeric vectors pack into Float64 blocks (`[numericKey, length, ...coordinates]`, up to 1 MiB blocks).
  - Live fallback preserves string keys and skips missing, malformed, non-finite, or wrong-dimension vectors (reporting counts in `skipped: { total, dimensionMismatch, unsupportedVector, nonFiniteSimilarity }`) while rejecting stored vectors whose squared magnitude overflows Float64 (`idb-vector-c2o`).
- **Memory & precision notes:** `maxBytes` covers retained packed buffers, **not** all browser heap or arbitrary source metadata. Version 1 uses Float64 (preserving JS-number precision) and is purely in-memory, not a database migration. `refresh()` evicts existing blocks before building the replacement.
- **Lifecycle:** Call `await db.close()` when finished with the parent `VectorDB` to release its IndexedDB connection before deleting the database; closing is idempotent and subsequent operations reject with `InvalidStateError`. External schema upgrades trigger `versionchange` and close the connection.

See [reports/packed-snapshot.md](../reports/packed-snapshot.md) for format details, resource bounds, measurements, and caveats.

### Snapshot Verification & Stress Commands

- `npm run measure:packed` — repeats the packed-storage browser measurement.
- `npm run test:packed` — verifies snapshot behavior, exact scores, rollback, and optional whitening in Chromium at small cardinality.
- `npm run measure:packed-snapshot` — opt-in high-cardinality measurement (`100,000 × 128` seeded vectors) asserting bit-identical keys, scores, and order against the plain scan, keeping its report and screenshot in a unique directory it prints. Kept separate from the correctness gate via [`.github/workflows/packed-stress.yml`](../.github/workflows/packed-stress.yml) (weekly schedule and packed-path pushes); `PACKED_SNAPSHOT_STRESS_COUNT` and `PACKED_SNAPSHOT_STRESS_DIR` resize or redirect it.

---

## Optional Int8 Code Side-Store with Bounded Exact Rerank

This opt-in, caller-owned side-store targets **non-resident, unfiltered** read-per-query workloads. It never changes `query()` or the packed snapshot path.

- **Measured trade-off:** At `100k × 128`, code reads plus bounded exact rerank measured **126.2 ms** versus **340.3 ms** for a packed Float32 snapshot; `100` candidates reached `recall@10 = 1.000` on the measured corpora (**not a universal recall guarantee**).
- **Exact Float64 rerank:** Int8 codes only select candidate primary keys; final similarities are always computed from the original Float64 vectors fetched in a single `readonly` transaction.
- **Contract specification:** See [ADR 0001: Side-Store Contract](adr/0001-side-store-contract.md) for all 12 contract invariants (key identity, store-wide epoch pinning, `eligibleKeys` equality, and candidate budget bounds) and [reports/side-store-query.md](../reports/side-store-query.md) for end-to-end benchmarks.

### Setup & Epoch Contract

1. Create an out-of-line `codes` object store in your own IndexedDB schema upgrade (`onupgradeneeded`).
2. Maintain a trustworthy **corpus-wide epoch** in your application: every insert, update, and delete of a vector must advance that epoch (preferably in the same transaction). A constant or per-record revision is **not** an epoch provider.
3. Supply a `getEpoch(db)` callback reading that live epoch. Missing or mismatched epochs reject and never silently fall back; never mutate the corpus without advancing the epoch. The caller owns rebuilding the side-store after changes.

```javascript
const getEpoch = async (db) => readCorpusEpochFromYourMetadataStore(db);

const stats = await vectors.buildSideStore({
  sideStore: "codes",
  getEpoch,
});

const { results, info } = await vectors.querySideStore(queryVector, {
  sideStore: "codes",
  getEpoch,
  epoch: stats.epoch,
  candidateBudget: 100, // default 300
  limit: 10,
});
// results contain exact { key, object, similarity }; keys are IndexedDB primary keys.
```

You can also bind defaults via `await vectors.createSideStore({ sideStore, key, epoch, candidateBudget, getEpoch })` (returning `{ build, query }`), or import low-level helpers `{ buildCodeRecord, scanSideStore, rerankCandidates }` from [`index.js`](../index.js).

### Options, Filtering & Write Cost

- **`candidateBudget`** defaults to `300`; at most `candidateBudget` original records are fetched by primary key in **one** `readonly` transaction.
- **`limit` and `threshold`** follow `query()` rules exactly: `threshold` in `[-1, 1]` is applied before truncation to `limit`, omit `threshold` for none, and an explicit `null` is refused.
- **`eligibleKeys`** may be supplied as an `Array` or `Set` of primary keys and is applied **before** `candidateBudget` using IndexedDB key-value equivalence (`indexedDB.cmp` semantics via canonical encoding, including `Date`, array, and binary keys). Record `predicate` functions and function-valued `eligibleKeys` are rejected.
- **When NOT to use the side-store:** For selective filters, prefer exact [`queryCandidates()`](api-and-contract.md#candidate-queries-querycandidates) on indexed or eligible originals — a 1% eligible set measured **89.8 ms** exact versus **100.2 ms** codes. Do not claim a filtered code-store speedup from these measurements. A resident working set also showed no speedup from int8 scanning.
- **Write & storage cost:** Codes add roughly 1 byte per dimension per row plus Float64 norms/quantization metadata and primary keys. Measured per-row code updates cost `5–323 µs`, while writing `100k` individual original records already costs `29–48 s` on the measurement VM. Caller-provided epoch correctness is essential: a lying or non-atomic epoch provider cannot be validated by this library.

---

## Optional Geometry Diagnostic and Whitening

`diagnose()` and `fitWhitening()` are optional utilities for inspecting coordinate variance concentration and experimenting with full-covariance regularized Cholesky whitening:

```javascript
import { diagnose, fitWhitening } from "idb-vector";

const vectors = [[10, 1], [20, 2], [30, 4], [40, 3]];
console.log(diagnose(vectors)); // count, dimensions, dominance, isotropicShare (1/d), relativeDominance, warning, limitation

const whitening = fitWhitening(vectors); // explicit opt-in; originals are untouched
const transformed = vectors.map((v) => whitening.transform(v));
const transformedQuery = whitening.transform([15, 2]); // use the SAME corpus fit
const reconstructed = whitening.inverse(transformed[0]); // original, within roundoff
// Insert transformed vectors into a SEPARATE VectorDB; compare against the original DB.
```

### Caveats & Complexity

- **Experimental & off by default:** Whitening is intended for experimenting with crowded embeddings, not as a general upgrade. Removing top principal directions harmed well-spread encoders in the cited study (cosine correlation `−0.014`); that is not the same intervention as whitening and does not prove retrieval-quality gains or losses for your data. Keep the originals and compare labelled retrieval results with whitening on vs. off.
- **Diagnostic limitations:** `diagnose()` reports a dimension-relative coordinate-variance heuristic (`dominance > 0.01 && relativeDominance > 2`); it cannot detect all correlated anisotropy or predict whether whitening will help, and unchanged rankings do not prove isotropy.
- **Compute & memory cost:** Full-covariance regularized Cholesky fitting in `fitWhitening()` takes `O(n d² + d³)` time and `O(d²)` extra memory — run it in a Web Worker for large corpora.
- **`regularization`** defaults to `1e-6` relative to mean trace variance (`regularization * trace / d`) and must be positive and finite. No automatic fitting or mutation of stored vectors occurs.

See [reports/packed-snapshot.md](../reports/packed-snapshot.md) for details and real-corpus whitening measurements.
