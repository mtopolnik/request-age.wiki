###`req`: factory of `ReqBuilder`s

`req` is used both as an object and a function.

####`req(<name>)` 
Returns a `ReqBuilder` for a named request.

####`req.<http-method>(<url>)` 
Returns a `ReqBuilder` for an unnamed request. 

`<http-method>` is one of `get`, `put`, `post`, `delete`, `head`, or `options`.

`<base-url>` is a string, commonly built by the `UrlBuilder`.

####`req.acceptableStatus(<status>)`
Sets the default for the range of HTTP response status code which are deemed as acceptable (not indicating a failure). Since this mutates the global state, it should be called inside the `init()` method. Calling it from `test()` will have unpredictable consequences.

`<status>` is one of:
- `any`: all responses are acceptable;
- `success`: only 200-something and 300-something status codes are acceptable;
- `ok`: only 200-something status codes are acceptable.

####`req.declare(<name>...)`
Declares the names of requests to be tracked in the GUI. Must be called before creating any named requests.

