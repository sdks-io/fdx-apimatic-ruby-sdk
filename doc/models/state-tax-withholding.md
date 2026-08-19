
# State Tax Withholding

Income in a state and its tax withholding

*This model accepts additional fields of type Object.*

## Structure

`StateTaxWithholding`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tax_withheld` | `Float` | Optional | Amount of state income tax withheld |
| `tax_id` | `String` | Optional | Filer's state tax id |
| `income` | `Float` | Optional | Income amount for state tax purposes |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
state_tax_withholding = StateTaxWithholding.new(
  tax_withheld: 61,
  tax_id: 'taxId2',
  income: 3.34,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

