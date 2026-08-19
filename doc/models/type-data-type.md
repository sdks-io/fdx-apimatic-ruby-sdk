
# Type Data Type

Specify which data type is requested using TaxDataTypeQuery parameter, to receive 'JSON' formatted tax data in `forms` property or PDF-formatted tax data encoded as Base64 in `pdf` property ('BASE64_PDF'). In TaxStatement response entity indicates which tax data property was returned

*This model accepts additional fields of type Object.*

## Enumeration

`TypeDataType`

## Fields

| Name |
|  --- |
| `BASE64_PDF` |
| `JSON` |

## Example

```ruby
type_data_type = TypeDataType::BASE64_PDF
```

