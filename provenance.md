# Provenance {#provenance}


This site is pinned to one upstream commit. The tree was cloned at that
exact revision, so the text on these pages cannot change under the reader's
feet.


## Upstream target {#upstream-target}


| Field | Value |
| --- | --- |
| Repository | `github.com/go-chi/chi` |
| Pinned commit | `c64ed7d6635f33a8b2feaff7dcfa55677023ac7d` |
| Commit date | 2026-11-07T16:51:20+01:00 |
| Commit subject | middleware: add tests for RequestSize (#1252) |
| Licence | MIT |
| Module path | `github.com/go-chi/chi/v5` |
| Packages documented | `./...` (chi, chi/middleware) |


## Generator {#generator}


| Field | Value |
| --- | --- |
| Tool | Sourcey 3.9.5 (MIT, published on npm as `sourcey`) |
| Adapter | `godoc` (snapshot mode) |
| Node.js | v24.22.1 |
| Go toolchain | go1.25.4 (used only to produce the snapshot) |
| Snapshot SHA-256 | `387a85fb146b2901976882343b9d001e11bd8d9db83bd0eb356ddfa74e0a619e` |


## Exact commands {#exact-commands}


```sh
git clone https://github.com/go-chi/chi.git chi
git -C chi checkout c64ed7d6635f33a8b2feaff7dcfa55677023ac7d

npm install sourcey@3.9.5

# Take the godoc snapshot from the pinned tree:
sourcey godoc -m . -p "./..." -o godoc.json
# Sourcey: wrote godoc snapshot for github.com/go-chi/chi/v5
#   Packages:    2

# Build the site from the committed snapshot (no Go needed):
sourcey build -c sourcey.config.ts -o dist
```


## Why snapshot mode {#why-snapshot-mode}


`godoc.json` is committed next to `sourcey.config.ts` and the adapter runs
with `mode: "snapshot"`. The published site is therefore a pure function of
the pinned upstream commit and the committed snapshot, and any third party
can rebuild and re-verify it without installing Go.
