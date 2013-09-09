HTTP requests are built by the `ReqBuilder` object, obtained with

```javascript
req(<name>).<http-method>(<url>)
```
Here `<name>` is the name under which the request will be known in the GUI. If a request needs to be executed, but not shown in the GUI, the name can be left out:
```javascript
req.<http-method>(<url>)
```
Without explicit declaration, all named requests are tracked in the GUI. We can also explicitly enumerate all requests which we want to appear in the GUI:
```javascript
function init() {
  req.declare('getList', 'getOneItem');
  ...
}
```
This approach makes it easier to switch the tracking of individual requests on and off as needed.

##Build the URL

The URL can be specified in full as a string, or built using the URL builder, obtained by
```javascript
url(<base>)
```
The base URL must contain at least the URL scheme and authority parts; path segments, path parameters, query parameters, and fragment may be added by invoking the builder's methods `s()`, `pp()`, `q()`, and `frag()`, respectively. For example,
```javascript
url('http://example.org:8009').frag('mid').s('items','1').q('show','title only').s('details').pp('x','100')
```
will build this URL:
```url
http://example.org:8009/items/1/details;x=100?show=title+only#mid
```
Note how `s()`, `q()`, and `frag()` methods may be arbitrarily interleaved because each independently builds its own part of the URL. The `pp()` method adds parameters to the latest path segment, so it must be properly ordered with respect to the `s()` method.

To promote easy composition, all varargs methods (`s()`, `q()`, and `pp()`) also accept an array at any position. The array will be flattened out (recursively), as if its elements were individual arguments (parameter-value pairs must stay together, however). For example this allows the following definition:
```javascript
function commonQueryParams() {
   return ['show','title only', 'filter','user=damien'];
}
url('http://example.org').s('items').q(commonQueryParams())
```
The result is
```url
http://example.org/items?show=title+only&filter=user%253Ddamien
```

##Add body to the request
The method `body()` adds body to the request. There is special support to easily build an XML or JSON body. Any JavaScript object or array is automatically JSONized and there is an XML builder object:
```javascript
nsdecl('xa', 'http://example.org/xa');
xml('root', ns('xa')).el('items').el('item').att('id', '1').textel('name','item-one', 'desc','the first item')
```
will build this XML:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<xa:root xmlns:xa="http://example.org/xa">
  <xa:items>
    <xa:item id="1">
      <xa:name>item-one</xa:name>
      <xa:desc>the first item</xa:desc>
    </xa:item>
  </xa:items>
</xa:root>
```