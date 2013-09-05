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

If we need to extract data from the response, we should provide our own callback function. RequestAge has built-in functions to parse the response as JSON and XML; otherwise you may obtain the answer as a `String`, binary data, or a Java `InputStream`. The response object passed to the callback has the native `com.ning.http.client.Response` instance as its prototype, so all its methods are supported.

Let's say we receive an XML response:

```JavaScript
function init() { test(); }
function test() {
  req('example').get('http://www.example.org').go(function(r) {
    var id = xpath('/resp/user/id/text()').evaluateFirst(r.xmlBody());
  });
}
```

`r.xmlBody()` returns a JDOM2 document tree reflecting the parsed XML response. This is passed to Jaxen's XPath evaluator returned by the `xpath` built-in function. Evaluators are cached to avoid the cost of repeated compiling of the same XPath expression.

If you want to place another request based on the retrieved ID, you'll make it from inside the callback:

```JavaScript
function init() { test(); }
function test() {
  req('example').get('http://www.example.org').go(function(r) {
    var id = xpath('/resp/user/id/text()').evaluateFirst(r.xmlBody());
    req('getList').get(url('http://www.example.org').s(id, 'list')).go(function(r) {
      var firstItem = xpath('/resp/items/item[1]/text()').evaluateFirst(r.xmlBody());
    }
  });
}
```
