`BetterResponse` is the object received by the callback function passed to `ReqBuilder#go()` or `ReqBuilder#goDiscardingBody()`. It has a [`com.ning.http.client.Response`](http://asynchttpclient.github.io/async-http-client/apidocs/com/ning/http/client/Response.html) as its prototype and adds the methods documented below.

###`xmlBody()`
Returns the result of [`parseXml(response)`](https://github.com/mtopolnik/perftest-eclipse-plugin/wiki/Global-objects-and-functions#parsexmlinput), where `response` is the underlying `com.ning.http.client.Response` instance.

###`prettyXmlBody()`
Returns the result of [`prettyXml(response)`](https://github.com/mtopolnik/perftest-eclipse-plugin/wiki/Global-objects-and-functions#prettyxmlinput), where `response` is the underlying `com.ning.http.client.Response` instance.

###`jsonBody()`
Returns the result of parsing the response body as JSON.

###`stringBody()`
Returns the response body as a string (same as [`com.ning.http.client.Response#getResponseBody()`](http://asynchttpclient.github.io/async-http-client/apidocs/com/ning/http/client/Response.html#getResponseBody())