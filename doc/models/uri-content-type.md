
# Uri Content Type

The type of content at a given URI.

* `HTML`: The document is an HTML page which may be fetched with `Accept: text/html`
* `PDF`:  A document in [Portable Document Format](https://datatracker.ietf.org/doc/html/rfc8118) which may be fetched with `Accept: application/pdf`

*This model accepts additional fields of type Object.*

## Enumeration

`UriContentType`

## Fields

| Name |
|  --- |
| `HTML` |
| `PDF` |

## Example

```ruby
uri_content_type = UriContentType::HTML
```

