<!-- SPDX-License-Identifier: GPL-2.0-or-later -->
# PreCall

**Windows Recall the way people think it works.**

The real Windows Recall captures, OCRs, embeds, and indexes your desktop
*entirely locally* — which is precisely why it needed a Copilot+ NPU. PreCall
implements the counterfactual: the client workstation streams its desktop to a
configurable server over a reverse-RDP-style channel, and **all inference,
indexing, and storage happen on the central server** — exactly the architecture
critics assumed, and exactly the one that would have justified a datacenter
uplink upgrade.

## Components

| Piece | Language | Role |
|---|---|---|
| `crates/precall-proto` | Rust | Wire protocol: mux framing, handshake, RDPGFX PDUs, FILETIME, TLS pinning |
| `crates/precall-store` | Rust | Recall-identical `ukg.db` + `si_*` semantic stores + AES-256-GCM object store |
| `crates/precall-broker` | Rust | TLS 1.3 listener, PSK/cert/NTLM auth, frame+metadata ingestion |
| `crates/precall-api` | Rust | REST + WebSocket query surface (timeline, hybrid search, relaunch, analytics, export, wipe) |
| `crates/precall-client` | Rust | Windows capture service: DXGI frames, WASAPI loopback, WinRT OCR, UIA URL/file extraction, privacy gates |
| `crates/precall-probe` | Rust | Capability report: which Windows 10/11 APIs this system implements |
| `crates/precall-mock` | Rust | Headless client for end-to-end tests |
| `ai/` | Python | Central inference: embeddings, topics, whisper (`/embed/*`, `/topics`, `/transcribe`) |
| `web/` | React/TS | Recall-style UI: Timeline, Search, Analytics, live captures, Click-to-Do overlays |

> **Implementation note:** the architecture document specified the client in
> C++/C#. It is implemented in Rust against the `windows` crate (0.62) —
> identical Win32/WinRT surface, memory-safe by construction.

## Quickstart — server tier (Docker)

```bash
PRECALL_PSK=hunter2 PRECALL_API_TOKEN=tok docker compose up --build
# web UI → http://localhost/  • API → :8080  • broker TLS → :3390  • ai → :3000
```

Self-signed TLS is generated for development (`--self-signed`); mount
`PRECALL_TLS_CERT`/`PRECALL_TLS_KEY` for production.

## Quickstart — Windows 11 client

```powershell
cargo build --release -p precall-client
precall-client enroll --server YOUR_HOST:3390 --psk hunter2   # persists to HKCU\Software\Precall
precall-client install-service                              # registers the "Precall" service
precall-client run                                          # or run interactively
```

The endpoint is fully configurable (`--server`, env `PRECALL_SERVER`) and
defaults to `127.0.0.1:3390`. For self-signed servers, pin the cert fingerprint
(`--fingerprint`) once at enrollment; afterwards TLS is validated against the
pin, not the CA store.

Privacy gates run **on the client before upload**: process/domain exclusion
lists, protected-window detection (display affinity), pause/resume via the
server control channel.

### LiberNT (and other NT systems)

The client is written against Windows 10/11 but does not assume it: it opens
DXGI Desktop Duplication, requires that duplicator to deliver a frame, and
falls back to GDI screen reads (the composited desktop) when it does not. The
choice is logged, and `precall-probe` reports every capability the client can
degrade on without needing a broker:

```powershell
precall-probe                     # table: capture backend, OCR, UIA, WASAPI, SCM
precall-probe --json              # the same, machine readable
precall-probe --require-capture   # exit 1 when there is no capture path
```

On [LiberNT](https://github.com/LiberNT/LiberNT) — a Windows 11-compatible NT
operating system that ships no Recall — this is what makes PreCall its Recall
substitute. `docs/libernt.md` carries the API matrix with the evidence from the
LiberNT tree, the license reasoning, the verification plan, and the one real
gap (LiberNT has no `Windows.Media.Ocr`, so Click-to-Do text is missing while
capture, timeline and search work). `integration/libernt/` holds the files to
carry into that tree.

## API surface (`/api/v1`)

```
GET  /timeline?client&before&limit     Recall-style paged timeline
POST /search                           {query, mode: fts|semantic|hybrid|image, image, app_filter, time_range}
GET  /snapshot/{id}?client             decrypted JPEG snapshot
GET  /regions/{id}?client              OCR regions (Click-to-Do data)
POST /relaunch                         {window_capture_id} → activation_uri / fallback_uri
GET  /apps  /web  ?client              dwell analytics
GET  /clients                          enrolled clients
GET  /export?client                    GDPR-style per-client dump
DELETE /client/{id}/data               right-to-erasure wipe
WS   /live?client                      live capture feed
GET  /health
```

Search answers with `{results, legs}` and, when a leg could not run, a
`notes` array naming it — a missing capability is reported, never silently
returned as "no matches". The legs are:

| leg | runs when | needs |
|---|---|---|
| `fts` | `mode` is `hybrid`/`fts` | nothing |
| `text-semantic` | `mode` is `hybrid`/`semantic` | `ukg.db` OCR text + either embedder |
| `image-semantic` | `image` (base64 JPEG or data URL) is supplied | screenshots embedded into `SemanticImageStore.db` |
| `image-text` | `mode` is `hybrid`/`semantic` and the AI service has CLIP | `ai-cpu`/`ai-cuda` extra (`/embed/image-text`) |

Results are ranked by **relevance**, with recency only as a tie-break.
`relevance_score` is a reciprocal-rank-fusion score (higher is better), not a
cosine similarity: legs are fused by `rank` because SQLite `bm25` and cosine
are different scales, and mixing them let an unrelated vector hit outrank an
exact lexical match. Within a leg, a semantic candidate with no positive
similarity is dropped — the flat scan returns every stored item, so the
zero/negative tail is the whole store, not a match.

`time_range` and `app_filter` apply to **every** leg — and they are applied
*during* each leg's scan, not to an already-truncated top-k, so an eligible
capture that ranks below the cut is still found. Each leg offers a window four
times deeper than the final result count before fusion (capped at the FTS
limit), because rank fusion needs the union of the legs' candidate windows: a
capture ranked just outside `limit` by one leg and inside it by another must
still combine both ranks.

A search that needs the AI service reports its state honestly: `notes` names a
leg that could not run, and an image query returns **503** while the service is
down (retryable) rather than an empty result set. `/embed/image-text`
deliberately answers **501** when no CLIP stack is installed: the deterministic
hash fallback has no shared text/image space, so answering with a hash
embedding would turn text→image search into an arbitrary ranker.

Image embeddings survive the two cases a `IsProcessed` flag cannot express:
captures processed by an older, text-only build are **backfilled** from the
stored screenshots, and a capture whose embedding failed while the AI service
was down is **retried** rather than lost. Per-capture state lives in
`PrecallImageEmbedding` (`pending`/`done`/`skipped`); `skipped` records why
(no timestamp, non-JPEG frame, refused input) and is never retried. **Both**
queues back off for a minute and are ordered least-recently-attempted first, so
a handful of stuck captures cannot starve the rest of the backlog. The clock
they pace against is `PrecallEnrichAttempt` — touched by *every* attempt,
whichever leg, because a capture whose image leg is done while its text leg
keeps failing would otherwise never move off the front of the queue. Only
input-specific statuses (400/413/415/422) are terminal: 408/429, 5xx, transport
failures and even 401/404 are retried, because those clear when the deployment
is fixed. A read that fails is isolated to its own capture — one corrupt
screenshot cannot stall a client's whole backlog.

Embeddings carry the **vector space** that produced them (`space` on every
`/embed/*` response, `*_space_id` on `/health`), and that id is stamped into
each `si_*` store. Vectors from different encoders are incomparable even at the
same dimension, so when the space changes — enabling the AI service after
running with the built-in hash embedder, or switching models — the enricher
clears the affected store and rebuilds it, and a query that arrives before the
rebuild reports the mismatch in `notes` instead of ranking incomparable
vectors. (The Rust and Python hash fallbacks are different functions and carry
different ids.)

## Repo layout

```
crates/        Rust workspace (proto → store → broker/api/client/probe/mock)
ai/            Python inference service (uv; extras: ai-cpu, ai-cuda, ai-rocm, whisper)
web/           React + Vite frontend
deploy/        Dockerfiles for the server tier
docs/          architecture.md (design doc), protocol.md (wire spec), libernt.md (port)
integration/    files to carry into another tree (libernt/)
docker-compose.yml
```

## Build & test

```bash
cargo check --workspace          # msvc toolchain on Windows runners
cargo test  --workspace
cd ai  && uv sync --extra dev && uv run pytest
cd web && npm ci && npm run build
```

CI: `.github/workflows/ci.yml` — Rust on `windows-latest` (the client is
Win32-only), Python and web on Ubuntu; server Docker images build only the
Linux-compatible crates.

## License

GPL-2.0-or-later. See `LICENSE`.
