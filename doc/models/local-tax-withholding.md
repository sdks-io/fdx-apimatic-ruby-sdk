
# Local Tax Withholding

Income in a locality and its tax withholding

*This model accepts additional fields of type Object.*

## Structure

`LocalTaxWithholding`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tax_withheld` | `Float` | Optional | Amount of local income tax withheld |
| `locality_name` | `String` | Optional | Locality name |
| `income` | `Float` | Optional | Income amount for local tax purposes |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
local_tax_withholding = LocalTaxWithholding.new(
  tax_withheld: 175.2,
  locality_name: 'localityName2',
  income: 145.14,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

