
# Monetary Amount 3

Commission for covered period

*This model accepts additional fields of type Object.*

## Structure

`MonetaryAmount3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode7`](../../doc/models/iso-4217-currency-code-7.md) | Optional | Currency code of the monetary amount |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
monetary_amount3 = MonetaryAmount3.new(
  amount: 98.58,
  currency: Iso4217CurrencyCode7::GNF,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

