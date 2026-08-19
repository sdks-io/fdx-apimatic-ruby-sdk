
# Payment Amounts

Year to date amounts for current and previous years

*This model accepts additional fields of type Object.*

## Structure

`PaymentAmounts`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `total` | [`MonetaryAmount9`](../../doc/models/monetary-amount-9.md) | Required | Total gross pay for covered period |
| `base` | [`MonetaryAmount1`](../../doc/models/monetary-amount-1.md) | Optional | Base pay part of Gross pay for covered period |
| `bonus` | [`MonetaryAmount2`](../../doc/models/monetary-amount-2.md) | Optional | Bonus pay for covered period |
| `commission` | [`MonetaryAmount3`](../../doc/models/monetary-amount-3.md) | Optional | Commission for covered period |
| `overtime` | [`MonetaryAmount4`](../../doc/models/monetary-amount-4.md) | Optional | Overtime pay for covered period |
| `other_earnings` | [`Array[PayAmount]`](../../doc/models/pay-amount.md) | Optional | Other earnings received in covered period. With name, amount, and currency (and can optionally contain year-to-date amount) |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_amounts = PaymentAmounts.new(
  total: MonetaryAmount9.new(
    amount: 71.32,
    currency: Iso4217CurrencyCode7::KMF,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  base: MonetaryAmount1.new(
    amount: 221.48,
    currency: Iso4217CurrencyCode7::NOK,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bonus: MonetaryAmount2.new(
    amount: 28.78,
    currency: Iso4217CurrencyCode7::CNY,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  commission: MonetaryAmount3.new(
    amount: 19.08,
    currency: Iso4217CurrencyCode7::WST,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  overtime: MonetaryAmount4.new(
    amount: 44.08,
    currency: Iso4217CurrencyCode7::MXV,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  other_earnings: [
    PayAmount.new(
      amount: 117.02,
      currency: Iso4217CurrencyCode7::JOD,
      name: 'name0',
      year_to_date: 9.78,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PayAmount.new(
      amount: 117.02,
      currency: Iso4217CurrencyCode7::JOD,
      name: 'name0',
      year_to_date: 9.78,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PayAmount.new(
      amount: 117.02,
      currency: Iso4217CurrencyCode7::JOD,
      name: 'name0',
      year_to_date: 9.78,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

