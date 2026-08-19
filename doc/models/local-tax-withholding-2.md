
# Local Tax Withholding 2

Amount of local income tax withheld, if any

*This model accepts additional fields of type Object.*

## Structure

`LocalTaxWithholding2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tax_withheld` | `Float` | Optional | Amount of local income tax withheld |
| `locality_name` | `String` | Optional | Locality name |
| `income` | `Float` | Optional | Income amount for local tax purposes |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
local_tax_withholding2 = LocalTaxWithholding2.new(
  tax_withheld: 21.42,
  locality_name: 'localityName4',
  income: 213.08,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

