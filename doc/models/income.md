
# Income

Provides a person's employment income details. Applicable only for VOIE (Verification of Income and Employment) data retrieval

*This model accepts additional fields of type Object.*

## Structure

`Income`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `base_rate` | [`BasePayrollRate1`](../../doc/models/base-payroll-rate-1.md) | Optional | The employee's base payroll rate |
| `payroll_frequency` | [`PayrollFrequencyType1`](../../doc/models/payroll-frequency-type-1.md) | Required | The frequency of payments. In pay period length order, one of DAILY, WEEKLY, BI-WEEKLY, SEMI-MONTHLY, EVERY 2.6 WEEKS, EVERY 4 WEEKS, MONTHLY, EVERY 5.2 WEEKS, QUARTERLY, SEMI-ANNUALLY, ANNUALLY, OTHER |
| `other_frequency` | `String` | Optional | Description of the frequency, required if specified as OTHER |
| `latest_pay_date` | `Date` | Optional | The date of employee's most recent pay |
| `latest_pay_period_end_date` | `Date` | Optional | The end date of employee's most recent pay period |
| `annual_pay` | [`AnnualPaymentAmounts1`](../../doc/models/annual-payment-amounts-1.md) | Optional | Year-to-date pay for current year and total annual pay for previous years |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
income = Income.new(
  payroll_frequency: PayrollFrequencyType1::EVERY_4_WEEKS,
  base_rate: BasePayrollRate1.new(
    rate: MonetaryAmount6.new(
      amount: 238.12,
      currency: Iso4217CurrencyCode7::NAD,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    rate_type: PayrollRateType3::BI_WEEKLY,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  other_frequency: 'otherFrequency8',
  latest_pay_date: Date.iso8601('2021-07-15'),
  latest_pay_period_end_date: Date.iso8601('2021-07-15'),
  annual_pay: AnnualPaymentAmounts1.new(
    year: 218,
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
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

