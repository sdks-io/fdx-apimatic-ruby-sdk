
# Monetary Amount

Monetary amount and its currency code

*This model accepts additional fields of type Object.*

## Structure

`MonetaryAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode7`](../../doc/models/iso-4217-currency-code-7.md) | Optional | Currency code of the monetary amount |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
monetary_amount = MonetaryAmount.new(
  amount: 202.02,
  currency: Iso4217CurrencyCode7::UYW,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

