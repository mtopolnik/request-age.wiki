HTTP requests are built by the `ReqBuilder` object, obtained by either

```javascript
req(<name>).<http-method>(<url>)
```
or
```javascript
req.<http-method>(<url>)
```
The first form creates a named request, one which will be tracked in the stress testing session; the second one creates an unnamed request, which will not be tracked.

##Build the URL

The URL can be specified in full as a string, or built using the URL builder, obtained by
```javascript
url(<base>)
```
The URL base must contain at least the URL scheme and authority parts; path segments, path parameters, query parameters, and fragment may be added by invoking the builder's methods `s`, `pp`, and `q`, respectively. For example,
```javascript
url('http://example.org:8009').frag('mid').s('items','1').q('show','title only').s('details').pp('x','100')
```
will build this URL:
```url
http://example.org:8009/items/1/details;x=100?show=title+only#mid
```
Note how the methods may be interleaved because each builds its own part of the URL. The exception is the `pp` method, which adds parameters to the latest path segment.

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