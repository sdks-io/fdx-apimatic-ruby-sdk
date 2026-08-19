
# Monetary Amount 5

Net pay for covered period

*This model accepts additional fields of type Object.*

## Structure

`MonetaryAmount5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode7`](../../doc/models/iso-4217-currency-code-7.md) | Optional | Currency code of the monetary amount |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
monetary_amount5 = MonetaryAmount5.new(
  amount: 199.02,
  currency: Iso4217CurrencyCode7::GMD,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

