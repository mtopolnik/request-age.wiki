###`req`

Factory of `ReqBuilder`s. It is used both as an object and a function.

####`req(<name>)` 
Returns a `ReqBuilder` for a named request.

####`req.<http-method>(<url>)` 
Returns a `ReqBuilder` for an unnamed request. 

`<http-method>` is one of `get`, `put`, `post`, `delete`, `head`, or `options`.

`<base-url>` is a string, commonly built by the `UrlBuilder`.

####`req.acceptableStatus(<status>)`
Sets the default for the range of HTTP response status code which are deemed as acceptable (not indicating a failure).

`<status>` is one of:
- `any`: all responses are acceptable;
- `success`: only 200-something and 300-something status codes are acceptable;
- `ok`: only 200-something status codes are acceptable.

