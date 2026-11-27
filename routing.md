# Routing {#routing}


chi routes are registered per HTTP method with `Get`, `Post`, `Put`,
`Patch`, `Delete`, and friends, or for every method at once with `Handle`
and `HandleFunc`. A `Router` is itself an `http.Handler`, so routers
compose: any router can be mounted inside another.


## URL parameters {#url-parameters}


Braces declare named parameters. Handlers read them with `chi.URLParam`:

```go
r.Get("/articles/{articleID}", func(w http.ResponseWriter, r *http.Request) {
	id := chi.URLParam(r, "articleID")
	// ...
})
```

Parameters can carry a regular-expression constraint, and a single segment
can mix literals and parameters:

```go
r.Get("/{month}-{day}-{year}", listArticlesByDate) // GET /01-16-2017
r.Get("/{articleSlug:[a-z-]+}", getArticleBySlug)  // GET /home-is-toronto
```

A trailing `*` wildcard captures the rest of the path and is available as
`chi.URLParam(r, "*")`.


## Route groups and sub-routers {#route-groups-and-sub-routers}


`Route` creates a sub-router under a pattern prefix. Middleware added with
`Use` inside the group applies only to that group, which is how chi keeps
large APIs decomposable:

```go
r.Route("/articles", func(r chi.Router) {
	r.With(paginate).Get("/", listArticles) // GET /articles
	r.Post("/", createArticle)              // POST /articles
	r.Get("/search", searchArticles)        // GET /articles/search

	r.Route("/{articleID}", func(r chi.Router) {
		r.Use(ArticleCtx) // load the article into the request context
		r.Get("/", getArticle)
		r.Put("/", updateArticle)
		r.Delete("/", deleteArticle)
	})
})
```

`With` attaches inline middleware to a single route without affecting its
siblings. `Group` creates a sub-router with its own middleware stack but no
new path prefix. `Mount` attaches an existing `http.Handler` — often a
router from another package — at a pattern.


## Request-scoped values {#request-scoped-values}


Middleware communicates with handlers through the request context. The
idiomatic pattern loads a resource once in middleware and reads it in every
handler below:

```go
func ArticleCtx(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		article, err := loadArticle(chi.URLParam(r, "articleID"))
		if err != nil {
			http.Error(w, http.StatusText(404), 404)
			return
		}
		ctx := context.WithValue(r.Context(), articleKey, article)
		next.ServeHTTP(w, r.WithContext(ctx))
	})
}
```


## Introspection {#introspection}


`chi.Walk` visits every registered route with its method, pattern, and
handler, which powers route listing and documentation generation.
`r.Routes()` exposes the route tree directly. When a request matches no
route, chi calls the handler set with `NotFound`; when the path matches but
the method does not, it calls the `MethodNotAllowed` handler.

The [Go API](https://reyxnal.github.io/chi-docs/api.md) reference lists every method on `Router` and `Mux` with
its signature.
