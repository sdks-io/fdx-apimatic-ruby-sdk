
# Currency Entity 2

Currency if different from that of account

*This model accepts additional fields of type Object.*

## Structure

`CurrencyEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency_rate` | `Float` | Optional | Currency rate between original and converted currency |
| `currency_code` | [`Iso4217CurrencyCode5`](../../doc/models/iso-4217-currency-code-5.md) | Optional | ISO 4217 currency code |
| `original_currency_code` | [`Iso4217CurrencyCode1`](../../doc/models/iso-4217-currency-code-1.md) | Optional | Original ISO 4217 currency code |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
currency_entity2 = CurrencyEntity2.new(
  currency_rate: 6.52,
  currency_code: Iso4217CurrencyCode5::XUA,
  original_currency_code: Iso4217CurrencyCode1::XPF,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

