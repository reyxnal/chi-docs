# Introduction {#introduction}


`chi` is a lightweight, idiomatic and composable router for building Go HTTP
services. It is especially good at helping you write large REST API services
that stay maintainable as your project grows and changes.

chi is built on the `context` package to handle signaling, cancelation and
request-scoped values across a handler chain. The core router
`github.com/go-chi/chi/v5` is small — under 1000 lines of code — and the
optional `middleware` subpackage ships a production-ready middleware stack.


## Design goals {#design-goals}


- **Project structure** — deconstruct a large system into many small parts:
  route groups, inline middleware, and sub-router mounting.
- **Standard handlers** — 100% compatible with `net/http`; any handler or
  middleware in the ecosystem that works with `net/http` works with chi.
- **Context control** — value chaining, cancellations and timeouts through
  the request context.
- **No external dependencies** — plain Go standard library plus `net/http`.

chi runs in production at Pressly, Cloudflare, Heroku, 99Designs, and many
others.


## Where to go next {#where-to-go-next}


- [Quickstart](https://reyxnal.github.io/chi-docs/quickstart.md) — install chi and serve your first route.
- [Routing](https://reyxnal.github.io/chi-docs/routing.md) — patterns, URL parameters, route groups, and
  sub-routers.
- [Middleware](https://reyxnal.github.io/chi-docs/middleware.md) — the bundled middleware stack and how to order
  it.
- [Go API](https://reyxnal.github.io/chi-docs/api.md) — the complete package reference for `chi` and
  `chi/middleware`, extracted from the pinned source tree.
