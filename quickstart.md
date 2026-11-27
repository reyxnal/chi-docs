# Quickstart {#quickstart}



## Install {#install}


```sh
go get -u github.com/go-chi/chi/v5
```

chi has no external dependencies beyond the Go standard library.


## Hello, chi {#hello-chi}


```go
package main

import (
	"net/http"

	"github.com/go-chi/chi/v5"
	"github.com/go-chi/chi/v5/middleware"
)

func main() {
	r := chi.NewRouter()
	r.Use(middleware.Logger)
	r.Get("/", func(w http.ResponseWriter, r *http.Request) {
		w.Write([]byte("welcome"))
	})
	http.ListenAndServe(":3000", r)
}
```

`chi.NewRouter()` returns a `chi.Router` that itself implements
`http.Handler`, so it drops straight into `http.ListenAndServe` or any
`http.Server`. Handlers are ordinary `http.HandlerFunc` values — nothing
chi-specific leaks into your handler signatures.


## A base middleware stack {#a-base-middleware-stack}


Most services start from the same four middlewares:

```go
r := chi.NewRouter()

// A good base middleware stack
r.Use(middleware.RequestID)
r.Use(middleware.ClientIPFromRemoteAddr) // pick one ClientIPFrom* based on your infra
r.Use(middleware.Logger)
r.Use(middleware.Recoverer)

// Set a timeout value on the request context (ctx), that will signal
// through ctx.Done() that the request has timed out and further
// processing should be stopped.
r.Use(middleware.Timeout(60 * time.Second))
```

`middleware.Timeout` bounds how long a handler may run before its context is
canceled; handlers that watch `r.Context().Done()` stop work promptly. See
[Middleware](https://reyxnal.github.io/chi-docs/middleware.md) for the full catalog and ordering guidance.


## Next steps {#next-steps}


- [Routing](https://reyxnal.github.io/chi-docs/routing.md) covers URL parameters, regex constraints, route
  groups, and mounting sub-routers.
- The [Go API](https://reyxnal.github.io/chi-docs/api.md) tab documents every exported symbol in `chi` and
  `chi/middleware` with signatures and source links.
