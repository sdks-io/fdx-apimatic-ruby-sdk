
# Annual Payment Amounts 1

Year-to-date pay for current year and total annual pay for previous years

*This model accepts additional fields of type Object.*

## Structure

`AnnualPaymentAmounts1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `year` | `Integer` | Required | The year in which this income was earned |
| `gross_pay` | [`PaymentAmounts2`](../../doc/models/payment-amounts-2.md) | Required | Gross pay for covered period |
| `net_pay` | [`MonetaryAmount5`](../../doc/models/monetary-amount-5.md) | Optional | Net pay for covered period |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
annual_payment_amounts1 = AnnualPaymentAmounts1.new(
  year: 130,
  gross_pay: PaymentAmounts2.new(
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
      )
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  net_pay: MonetaryAmount5.new(
    amount: 9.88,
    currency: Iso4217CurrencyCode7::VND,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

