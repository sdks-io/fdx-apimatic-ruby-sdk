
# Pay Amount

The payment amount and year-to-date amount, with optional name and/or currency, for this named pay element, earning or deduction. (Inherits properties `amount` and `currency` from `MonetaryAmount`)

*This model accepts additional fields of type Object.*

## Structure

`PayAmount`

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
pay_amount = PayAmount.new(
  amount: 20.46,
  currency: Iso4217CurrencyCode7::FKP,
  name: 'name4',
  year_to_date: 86.78,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

