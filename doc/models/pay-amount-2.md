
# Pay Amount 2

Net pay and year-to-date amounts and currency for this paystub

*This model accepts additional fields of type Object.*

## Structure

`PayAmount2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode7`](../../doc/models/iso-4217-currency-code-7.md) | Optional | Currency code of the monetary amount |
| `name` | `String` | Optional | Name of this pay element, earning or deduction, if needed |
| `year_to_date` | `Float` | Optional | Year-to-date currency amount for this pay element, earning or deduction, if relevant |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
pay_amount2 = PayAmount2.new(
  amount: 126.52,
  currency: Iso4217CurrencyCode7::NOK,
  name: 'name0',
  year_to_date: 19.28,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

