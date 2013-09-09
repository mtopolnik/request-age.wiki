1. Create a project in Eclipse. Any project type will do, for example a simple "Project";

2. create a file, name it `example.js`, and copy this into it:
```javascript
function init() {
  test();
}

function test() {
  req('example').get('http://www.example.org').go(spy);
}
```
Replace the URL with something that will give a succesful response. **WARNING: choose the URL wisely, you don't want to get blacklisted as a DoS attacker of a public service!**

3. right-click on the editor area, choose Run As -> RequestAge Script (or use the Run shortcut: Ctrl-F11 or ⌘+⇧+F11);

4. the RequestAge and RequestAge History views should appear;

5. in the RequestAge view, find the slider to the left: this is the *throttle*. Apply it gently and watch what happens on the histogram.


###Script explained

It will stress-test an HTTP GET request to `wwww.example.org`. The `req()` function returns a request builder, and its `go()` method makes the request execute. `go(spy)` means that the `spy` function will be called with the response. `spy` is a built-in function which logs its argument at the `DEBUG` level. The logging level is configured to `DEBUG` only during the initial call to `init()`, then switches to `INFO`, so this way you'll get just the first result in the logs and the main stress testing session will not inundate the logs. For exceptional cases where you want logging to remain on during the stress test, there is also the `infoSpy` function.

###More scripting

If we need to extract data from the response, we should provide our own callback function. *RequestAge* has built-in functions to parse the response as JSON and XML; otherwise you may obtain the response body as a `String`, binary data, or a Java `InputStream`. The response object passed to the callback has the native `com.ning.http.client.Response` instance as its prototype, so all its methods are supported.

Let's say we receive an XML response:

```javascript
function init() { test(); }
function test() {
  req('example').get('http://www.example.org').go(function(r) {
    var id = xpath('/resp/user/id/text()').evaluateFirst(r.xmlBody());
  });
}
```

`r.xmlBody()` returns a JDOM2 document tree reflecting the parsed XML response. This is passed to Jaxen's XPath evaluator returned by the `xpath` built-in function. Evaluators are cached to avoid the cost of repeated compiling of the same XPath expression.

If you want to place another request based on the retrieved ID, you'll make it from inside the callback:

```javascript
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
Note that we now build our URL using the `url` function, which returns a URL builder object. Its method `s` adds path segments to the URL (you can read the method as "slash", if you like). So for example our URL will be `http://www.example.org/2343/list`. Again we supply a callback and extract the first list item.

Now the main pattern of the asynchronous coding style is emerging: each successive HTTP request requires another callback to process it. If all the functions are defined in-place as above, the nesting level gets ever deeper. The preferred style, well-supported by the semantics of JavaScript's function scope, would be to define each function directly inside the `test` function:
```javascript
function init() { test(); }
function test() {
  var id, firstItem;
  function step1() {
    req('example').get('http://www.example.org').go(step2);
  }
  function step2(r) {
    id = xpath('/resp/user/id/text()').evaluateFirst(r.xmlBody());
    req('getList').get(url('http://www.example.org').s(id, 'list')).go(step3);
  }
  function step3(r) {
    firstItem = xpath('/resp/items/item[1]/text()').evaluateFirst(r.xmlBody());
  }
  step1();
}
```
