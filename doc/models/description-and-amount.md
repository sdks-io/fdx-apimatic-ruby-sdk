
# Description and Amount

Description and amount pair used on IRS W-2, etc.

*This model accepts additional fields of type Object.*

## Structure

`DescriptionAndAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `String` | Optional | Description |
| `amount` | `Float` | Optional | Amount |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
description_and_amount = DescriptionAndAmount.new(
  description: 'description4',
  amount: 29.98,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

