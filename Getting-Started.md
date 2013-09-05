This can be used as a minimalist example of a testing script:

```JavaScript
function init() {
  test();
}

function test() {
  req('example').get('http://www.example.org').go(spy);
}
```

It will stress-test an HTTP GET request to `wwww.example.org`. The `req()` function returns a request builder, and its `go()` method makes the request execute. `go(spy)` means that the `spy` function will be called with the response. `spy` is a built-in function which logs its argument at the `DEBUG` level. The log level is at `DEBUG` only during the initial call to `init()`, then switches to `INFO`, so this way you'll get just the first result in the logs and the main stress testing session will not inundate the logs. For exceptional cases where you want logging to remain on during the stress test, there is also the `infoSpy` function.

