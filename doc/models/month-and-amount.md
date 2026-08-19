
# Month and Amount

Month and amount pair used on IRS Form 1099-K, etc.

*This model accepts additional fields of type Object.*

## Structure

`MonthAndAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `month` | [`MonthAbbreviation1`](../../doc/models/month-abbreviation-1.md) | Optional | Month |
| `amount` | `Float` | Optional | Amount |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
month_and_amount = MonthAndAmount.new(
  month: MonthAbbreviation1::NOV,
  amount: 24.56,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

