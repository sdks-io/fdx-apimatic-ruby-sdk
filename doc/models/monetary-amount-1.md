
# Monetary Amount 1

Base pay part of Gross pay for covered period

*This model accepts additional fields of type Object.*

## Structure

`MonetaryAmount1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode7`](../../doc/models/iso-4217-currency-code-7.md) | Optional | Currency code of the monetary amount |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
monetary_amount1 = MonetaryAmount1.new(
  amount: 213,
  currency: Iso4217CurrencyCode7::XPF,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

