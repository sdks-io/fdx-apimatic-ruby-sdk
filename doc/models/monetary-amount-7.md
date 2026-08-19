
# Monetary Amount 7

Amount of the check/cheque or direct deposit amount

*This model accepts additional fields of type Object.*

## Structure

`MonetaryAmount7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode7`](../../doc/models/iso-4217-currency-code-7.md) | Optional | Currency code of the monetary amount |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
monetary_amount7 = MonetaryAmount7.new(
  amount: 220.04,
  currency: Iso4217CurrencyCode7::TWD,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

