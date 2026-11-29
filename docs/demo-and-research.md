# Wikipedia Demo, Architecture Research & Benchmarks

This guide covers the offline Wikipedia search demo, local loopback servers, the architecture research report pipeline, browser test suites, and the real-vector recall benchmarks.

For gate timing budgets and test-tier partitioning (`test:fast`, `test:middle`, full gate, `gate:research`), see [docs/speed.md](speed.md).

---

## Offline Wikipedia Search Demo

- **Live demo:** [paulkinlan.github.io/idb-vector/demo/](https://paulkinlan.github.io/idb-vector/demo/)
- **Documentation & limits:** [demo/README.md](../demo/README.md) (attribution, asset checksums, integrity boundary, reproduction steps)
- **Compute & storage lab:** [demo/compute/README.md](../demo/compute/README.md) (experimental comparison across IndexedDB cursor, JS, WASM-SIMD, and WebGPU — does not change the library API)

Explicitly load **250** or **2,000** real Wikipedia passages into IndexedDB, type any English question, then turn networking off and search again. The local quantized `all-MiniLM-L6-v2` encoder requires no API key, and load, database-commit, question-encoding, and database-search timings are reported separately.

- **Offline boundary:** Once loaded, the open page works offline; **reloading or reopening the page still requires networking** (no service worker is installed).
- **Download size:** First load downloads about **35–39 MB**, including the quantized model and ONNX WASM runtime.

---

## Local Demo Servers (Loopback Only)

| Command | Purpose | Notes |
| --- | --- | --- |
| `npm run demo` | Synthetic dataset demo & metadata-index comparisons | Node 22+; opens loopback URL with no model downloads or fixed ports |
| `npm start` / `npm run demo:wikipedia` | Local Wikipedia search demo server | Binds `127.0.0.1` on an ephemeral port using an allowlist |

The allowlist server serves **only** `demo/**`, `index.js`, and the `utils/` modules imported by the demo, returning `404` for everything else. **Remote and LAN access is deliberately not supported** — nothing is exposed beyond loopback and there is no flag to widen binding. If you need to expose the demo from another machine, run your own static server explicitly for your chosen paths.

---

## Architecture Research Report

- **Live HTML report:** [paulkinlan.github.io/idb-vector/research/](https://paulkinlan.github.io/idb-vector/research/)
- **Source Markdown:** [research/architecture.md](../research/architecture.md)

The report analyzes IndexedDB access patterns, HNSW, WebGPU, and embedding anisotropy while preserving evidence labels, citations, contradictions, missing evidence, and dated publication notes separating original hypotheses from later measurements.

### Building & Verifying the Report

1. Edit [`research/architecture.md`](../research/architecture.md).
2. Rebuild [`research/index.html`](../research/index.html):
   ```sh
   npm ci && npm run build:research
   ```
   - Uses committed **marked 17.0.4** (a build-only `devDependency`); `research/index.html` is self-contained with no runtime JavaScript or external dependencies.
   - Publication notes and styles live in [`tools/build-research.mjs`](../tools/build-research.mjs).
   - The [GitHub Pages workflow](../.github/workflows/pages.yml) rebuilds the report, checks `git diff --exit-code -- research/index.html`, and publishes `/research/` alongside `/demo/`.
3. Verify the rendered report in Chromium (raw-CDP helper):
   ```sh
   npm run test:research                  # local worktree verification
   npm run test:research -- --links       # also fetches external citations & visits representative sources
   npm run gate:research                  # 300 s bounded form used as the merger full gate's last leg
   RESEARCH_URL=https://paulkinlan.github.io/idb-vector/research/ npm run test:research
   ```
   - Screenshots and the `browser.json` receipt are written to `.cache/research-evidence/` (or `RESEARCH_EVIDENCE`).
   - See [docs/speed.md](speed.md) for why `npm run gate:research` keeps a 300 s timeout and how to run `--links` manually.

---

## Test Suites & Microbenchmarks

### Unit & Browser Verification

- **Unit tiers (no browser):**
  - `npm run test:fast` — pure unit suites guarded at runtime (`tests/support/fast-tier-guard.mjs`; forbids child processes, sockets, and repo cloning).
  - `npm run test:middle` — integration-shaped unit suites (staging, server routing, packlist, git-history coverage).
- **Full browser & contract suite (`npm test`):** Drives the demo in installed Chromium (`tests/browser.mjs`), followed by:
  - `npm run test:validation` (`tests/validation.mjs`) — numeric, options, and path contract (refusals, error classes/messages, zero partial writes).
  - `npm run test:candidates` (`tests/candidates.mjs`) — candidate queries against a full eligible-set oracle (selectivity, range endpoints, compound keys, duplicate index keys, missing metadata, caller-owned schemas).
  - `npm run test:eligibility` (`tests/eligibility.mjs`) — eligibility-before-top-k and threshold invariants.
  - `npm run test:isolation` (`tests/snapshot-isolation.mjs`) — single-transaction snapshot isolation during queries.
  - `npm run test:side-store` (`tests/side-store.mjs`) — ADR 0001 side-store invariants in IndexedDB.
  - `npm run test:cdp` (`tests/cdp-orphans.mjs`) — CDP browser process cleanup verification.
  - `npm run test:demo-restore` — offline Wikipedia demo restore trust verification.
  - `npm run test:middle` — middle unit tier.
- **Additional browser suites:** `npm run test:wikipedia`, `npm run test:packed`, `npm run test:compute`.

### Performance Measurements & Reports

- **`npm run measure`** — reproduces the `1k / 10k / 100k` browser study. See [reports/browser-analysis.md](../reports/browser-analysis.md) for exact trees, conditions, raw evidence, correctness findings, and cleanup guidance.
- **`npm run measure:candidates`** — adds the 40,000-record index build/write/storage measurement (kept out of `npm test`).
- **`npm run measure:packed`** and **`npm run measure:packed-snapshot`** — packed snapshot benchmarks (`100k × 128` stress leg owned by [`.github/workflows/packed-stress.yml`](../.github/workflows/packed-stress.yml); configured via `PACKED_SNAPSHOT_STRESS_COUNT` and `PACKED_SNAPSHOT_STRESS_DIR`). See [reports/packed-snapshot.md](../reports/packed-snapshot.md).
- **Compact candidate passes (research only, not in library):**
  ```sh
  node tools/evaluate-quantized-pass.mjs
  ```
  Measures int8, 1-bit sign, and coarse cosine buckets against the exact oracle ([reports/quantized-candidate-pass.md](../reports/quantized-candidate-pass.md)).
- **End-to-end int8 side-store query benchmark:**
  ```sh
  node tools/evaluate-side-store-query.mjs
  IDB_KUC9_SMOKE=1 node tools/evaluate-side-store-query.mjs # seconds-long smoke version
  ```
  Measures code reads, code scans, top-N original key fetches, and exact Float64 reranking ([reports/side-store-query.md](../reports/side-store-query.md)). Summary: the code store is **2.2–5.6× faster** and reads **3.9× fewer bytes** than a packed Float32 snapshot per query (and **15–42× faster** than a batched walk over individual records) on unfiltered non-resident reads, and must **not** be used for selectively filtered queries where fetching eligible originals by key and ranking them exactly is **7–17% faster** without a code store.

> [!NOTE]
> The browser demonstrations and measurements use disposable IndexedDB databases and can consume significant disk space at 100k+ vectors; see [reports/browser-analysis.md](../reports/browser-analysis.md) for cleanup notes and unverified boundaries.

---

## Real-Vector Recall Suite (Research Only)

This separate suite compares the library's default exact scan against an **experimental IVF index** using GloVe word vectors with shipped neighbours and real Wikipedia API embeddings. IVF remains research-only; optional whitening (`fitWhitening`) is a separate supported utility documented in [Snapshots, Side-Store & Geometry](snapshots-and-side-store.md#optional-geometry-diagnostic-and-whitening).

```sh
npm run real:prepare  # ~127 MB public GloVe download; Python 3 venv + pinned NumPy/h5py
npm run real:embed    # OPT-IN PAID OpenAI embeddings, reads OPENAI_API_KEY from environment
npm run real:measure  # cached data only: real Chromium, IndexedDB, raw JSON + screenshots
```

### Preparation, Cost Controls & Replay

- **Preparation (`real:prepare`):** Uses Python 3 (`tools/real-vector-requirements.txt`) and internet access to fetch public GloVe vectors.
- **Embedding (`real:embed`):** Fetches public Wikipedia extracts, holds out `40` queries, and embeds up to `10,040` passages with `text-embedding-3-small` at `256` dimensions. Estimated spend is capped at **$0.25 per prepared corpus** at the documented list price. Paid requests are cached in `.cache/real-vectors`; ambiguous failures retain a marker and are **not automatically retried**. API keys are never cached.
- **Measurement (`real:measure`):** Uses Node 22+ and installed Chromium (`IDB_VECTOR_CHROME` overrides). No API calls occur during measurement. Keep `.cache/real-vectors` to replay cached vectors without spending again (deleting it discards that cache; subsequent Wikipedia/model responses may differ, so compare recorded corpus hashes before comparing runs).
  - Each run writes measurements and screenshots to a unique per-run evidence directory under the system temp directory and prints the path when finished; set `IDB_REAL_REPORT` to pin the measurements file (screenshots live beside it).
  - Quick public-only run: `IDB_REAL_CORPORA=glove25-10000 npm run real:measure`.
  - Full run: `10k`, `100k`, and `1,183,514` GloVe vectors plus `10k` API embeddings (`40` queries per setting); allow several minutes and temporary disk space. Each approach owns a fresh profile and ephemeral server, deleting only that profile on exit. This is not a cold-disk or mobile benchmark.

### Corpus Integrity Pinning

Before reading any vector, the browser harness verifies every `<corpus>/manifest.json` — file digests, byte counts, the `40` held-out queries, ground-truth neighbours, and IVF centroids — against [`test-harness/real-vector-pins.js`](../test-harness/real-vector-pins.js), refusing any corpus that is unpinned or no longer matches. Repinning is a commit, and [`tests/unit/real-vector-pins.test.mjs`](../tests/unit/real-vector-pins.test.mjs) asserts that pins agree with the committed `reports/real-*.json` evidence so published numbers cannot drift silently.
