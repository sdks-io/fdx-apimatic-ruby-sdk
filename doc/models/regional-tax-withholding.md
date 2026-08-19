
# Regional Tax Withholding

Regional and/or locality tax withholding. Common names to use for regional withholdings are State, Local, State Unemployment Insurance, Voluntary Plan Disability Insurance, State Disability Insurance, and Temporary Disability Insurance. (Inheriting properties `amount`, `currency`, `name` and `yearToDate` from `PayAmount`)

*This model accepts additional fields of type Object.*

## Structure

`RegionalTaxWithholding`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode7`](../../doc/models/iso-4217-currency-code-7.md) | Optional | Currency code of the monetary amount |
| `name` | `String` | Required | Name of this pay element, earning or deduction, if needed |
| `year_to_date` | `Float` | Optional | Year-to-date currency amount for this pay element, earning or deduction, if relevant |
| `region` | `String` | Required | Name or code of state, province, canton, prefecture or sub-national region |
| `locality` | `String` | Optional | Name of sub-regional locality such as city, if any |
| `percent` | `Float` | Optional | Percentage rate for this regional or local tax withholding, if specified |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
regional_tax_withholding = RegionalTaxWithholding.new(
  amount: 155.76,
  name: 'name4',
  region: 'region0',
  currency: Iso4217CurrencyCode7::SAR,
  year_to_date: 207.48,
  locality: 'locality4',
  percent: 106.08,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

