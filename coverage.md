# Coverage {#coverage}


This reference documents the two public packages of the chi module,
`github.com/go-chi/chi/v5` and `github.com/go-chi/chi/v5/middleware`,
extracted from the pinned source tree named on the
[Provenance](https://reyxnal.github.io/chi-docs/provenance.md) page.


## Symbol counts {#symbol-counts}


Counts below come from a parse of the committed `godoc.json` snapshot —
every exported function, type, method, constant, and variable the snapshot
carries:

| Package | Functions | Types | Methods | Constants | Variables |
| --- | ---: | ---: | ---: | ---: | ---: |
| `chi` | 9 | 9 | 36 | 0 | 1 |
| `chi/middleware` | 48 | 11 | 9 | 1 | 5 |

That is **129 public symbols** in total, each rendered with its signature,
doc comment, and a link back to the source file it came from.


## What is intentionally out of scope {#what-is-intentionally-out-of-scope}


- The `_examples` directory: example programs are applications, not library
  API, and are best read in the repository itself.
- Sibling modules `go-chi/render`, `go-chi/docgen`, and `go-chi/cors`:
  separate modules with their own release cycles.
- Unexported symbols: the reference documents the public API surface only.


## Reading the reference {#reading-the-reference}


The [Go API](https://reyxnal.github.io/chi-docs/api.md) tab groups symbols by package. Types list their methods
inline, so the `Router` interface and the `Mux` implementation can be read
side by side. Because the site is built from a committed snapshot, the
reference a reader sees today is byte-identical to the reference the pinned
commit produces tomorrow.
