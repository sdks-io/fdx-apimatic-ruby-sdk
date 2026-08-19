
# Monetary Amount 9

Total gross pay for covered period

*This model accepts additional fields of type Object.*

## Structure

`MonetaryAmount9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode7`](../../doc/models/iso-4217-currency-code-7.md) | Optional | Currency code of the monetary amount |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
monetary_amount9 = MonetaryAmount9.new(
  amount: 7.12,
  currency: Iso4217CurrencyCode7::IDR,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

