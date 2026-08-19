
# Monetary Amount 6

The amount and currency of the base pay rate of employee

*This model accepts additional fields of type Object.*

## Structure

`MonetaryAmount6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode7`](../../doc/models/iso-4217-currency-code-7.md) | Optional | Currency code of the monetary amount |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
monetary_amount6 = MonetaryAmount6.new(
  amount: 186.26,
  currency: Iso4217CurrencyCode7::CZK,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

