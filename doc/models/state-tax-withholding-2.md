
# State Tax Withholding 2

Amount of state income tax withheld

*This model accepts additional fields of type Object.*

## Structure

`StateTaxWithholding2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tax_withheld` | `Float` | Optional | Amount of state income tax withheld |
| `tax_id` | `String` | Optional | Filer's state tax id |
| `income` | `Float` | Optional | Income amount for state tax purposes |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
state_tax_withholding2 = StateTaxWithholding2.new(
  tax_withheld: 252.8,
  tax_id: 'taxId2',
  income: 188.46,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

