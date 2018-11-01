To prepare your app you must add the following lines to the `main()` function on the `server.go` file. That will take care of initializing the server. 

```go
func main() {
	app := framework.New()
	app.Router.Get("/", YourHandler)
	app.Start()
}
```

### To Do

* The server listener is only listening in localhost:8000. This should be configurable using the .env file