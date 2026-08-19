
# Earning Component

A single named pay component earned on this paystub with amount and optional currency and/or year-to-date amount. Common names to use for earned components that would fall under OTHER type (in addition to names for BASE, BONUS, COMMISSION, and OVERTIME types) are Tips, Stock, Workers Compensation, Pension, and Severance. (Inheriting properties `amount`, `currency`, `name` and `yearToDate` from `PayAmount`)

*This model accepts additional fields of type Object.*

## Structure

`EarningComponent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode7`](../../doc/models/iso-4217-currency-code-7.md) | Optional | Currency code of the monetary amount |
| `name` | `String` | Optional | Name of this pay element, earning or deduction, if needed |
| `year_to_date` | `Float` | Optional | Year-to-date currency amount for this pay element, earning or deduction, if relevant |
| `rate` | `Float` | Optional | The rate used to calculate this earned component amount |
| `rate_type` | [`PayrollRateType1`](../../doc/models/payroll-rate-type-1.md) | Optional | The unit for this rate. In time period length order, one of HOURLY, DAILY, WEEKLY, BI-WEEKLY, SEMI-MONTHLY, EVERY 2.6 WEEKS, EVERY 4 WEEKS, MONTHLY, EVERY 5.2 WEEKS, QUARTERLY, SEMI-ANNUALLY, ANNUAL, OTHER |
| `hours` | `Float` | Optional | The number of hours paid for this component amount |
| `type` | [`EarningType`](../../doc/models/earning-type.md) | Optional | The GSE Mapping for a specific earning component. For a Government Sponsored Enterprise (GSE), such as Fannie Mae or Freddie Mac. One of BASE, BONUS, COMMISSION, OTHER, OVERTIME |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
earning_component = EarningComponent.new(
  amount: 112.8,
  currency: Iso4217CurrencyCode7::BHD,
  name: 'name8',
  year_to_date: 5.56,
  rate: 125.32,
  rate_type: PayrollRateType1::SEMI_MONTHLY,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

