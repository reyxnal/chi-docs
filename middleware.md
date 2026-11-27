# Middleware {#middleware}


The `github.com/go-chi/chi/v5/middleware` package ships the middleware most
HTTP services need, all written against plain `net/http` so each piece also
works outside chi. Register middleware with `r.Use(...)`; it runs in
registration order on the way in.


## Observability {#observability}


- `RequestID` assigns each request an ID, stored in the context and read
  back with `GetReqID`.
- `Logger` logs each request in a compact text format. `RequestLogger`
  accepts a custom `LogFormatter` when you need structured output, and
  `GetLogEntry` retrieves the active entry inside a handler.
- `Profiler` mounts Go's `net/http/pprof` handlers under `/debug`.
- `Heartbeat` answers a fixed path (for example `/ping`) without touching
  the rest of the chain — useful for load-balancer health checks.


## Resilience {#resilience}


- `Recoverer` recovers from panics, logs the stack, and returns 500 instead
  of dropping the connection.
- `Timeout(d)` cancels the request context after `d`; pair it with handlers
  that respect `ctx.Done()`.
- `Throttle` and `ThrottleBacklog` bound concurrent requests, shedding load
  with 429 responses instead of queueing unboundedly.
- `RequestSize` caps request-body size so a single upload cannot exhaust
  memory.


## Request shaping {#request-shaping}


- `CleanPath`, `RedirectSlashes`, and `StripSlashes` normalize URL paths
  before routing.
- `StripPrefix` and `PathRewrite` rewrite the request path for mounted
  handlers.
- `RealIP` and the `ClientIPFrom*` family resolve the client address from
  forwarding headers or the connection, depending on your proxy topology.
  Pick exactly one `ClientIPFrom*` variant that matches your infrastructure;
  `GetClientIP` and `GetClientIPAddr` read the result.
- `AllowContentType` and `AllowContentEncoding` reject requests whose
  `Content-Type` or `Content-Encoding` is not on an allow-list;
  `ContentCharset` validates charsets.
- `BasicAuth` adds HTTP basic authentication with a realm and credential
  map.


## Response shaping {#response-shaping}


- `Compress` and `NewCompressor` gzip responses for clients that accept
  them, with content-type filtering.
- `NoCache` sets headers that prevent caching.
- `SetHeader` and `RouteHeaders` set response headers globally or per
  route pattern.
- `GetHead` makes `HEAD` requests run the matching `GET` handler and
  discard the body.
- `Deprecation` and `Sunset` emit the RFC 9745 / RFC 8594 headers that warn
  clients an endpoint is going away.


## Composition helpers {#composition-helpers}


- `Maybe` applies a middleware only when a predicate on the request holds.
- `PageRoute` and `SupressNotFound` shape how sub-routers answer
  unmatched paths.
- `WrapResponseWriter` and `NewWrapResponseWriter` expose status and byte
  counts to logging middleware — the mechanism `Logger` itself uses.

Every function above is documented with its full signature in the
[Go API](https://reyxnal.github.io/chi-docs/api.md) reference.
