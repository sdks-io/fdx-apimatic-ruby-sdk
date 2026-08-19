
# Base Payroll Rate

Provides a person's base pay rate

*This model accepts additional fields of type Object.*

## Structure

`BasePayrollRate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `rate` | [`MonetaryAmount6`](../../doc/models/monetary-amount-6.md) | Required | The amount and currency of the base pay rate of employee |
| `rate_type` | [`PayrollRateType3`](../../doc/models/payroll-rate-type-3.md) | Required | The unit for the worker's rate. In time period length order, one of HOURLY, DAILY, WEEKLY, BI-WEEKLY, SEMI-MONTHLY, EVERY 2.6 WEEKS, EVERY 4 WEEKS, MONTHLY, EVERY 5.2 WEEKS, QUARTERLY, SEMI-ANNUALLY, ANNUAL, OTHER |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
base_payroll_rate = BasePayrollRate.new(
  rate: MonetaryAmount6.new(
    amount: 238.12,
    currency: Iso4217CurrencyCode7::NAD,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  rate_type: PayrollRateType3::EVERY_5_2_WEEKS,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

