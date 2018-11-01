Based on gorilla/mux router.

### By Method Type

```go
    c := &controllers.UsersController{}

    app.Router.Get("/users", c.Index)
    app.Router.Post("/users", c.Create)
    app.Router.Get("/users/{id}", c.Show)
    app.Router.Put("/users/{id}", c.Update)
    app.Router.Delete("/users/{id}", c.Delete)
```

### Resource Routes

```go
    // Or this will do the same as above
    app.Router.Resource("/users", &controllers.UserController{})
```

### Prefixes

```go
    app.Router.Group("/api", func(r *framework.Router) {
        c := &controllers.UserController{}
        r.Get("/rsers", c.Index)
    })
```
