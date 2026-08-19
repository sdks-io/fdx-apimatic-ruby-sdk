
# Federal Tax Withholding

National / federal tax withholding. Common names to use for federal withholdings are Federal, Social Security, and Medicare. (Inheriting properties `amount`, `currency`, `name` and `yearToDate` from `PayAmount`)

*This model accepts additional fields of type Object.*

## Structure

`FederalTaxWithholding`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Required | The monetary amount |
| `currency` | [`Iso4217CurrencyCode7`](../../doc/models/iso-4217-currency-code-7.md) | Optional | Currency code of the monetary amount |
| `name` | `String` | Required | Name of this pay element, earning or deduction, if needed |
| `year_to_date` | `Float` | Optional | Year-to-date currency amount for this pay element, earning or deduction, if relevant |
| `percent` | `Float` | Optional | Percentage rate for this federal tax withholding, if specified |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
federal_tax_withholding = FederalTaxWithholding.new(
  amount: 94.72,
  name: 'name0',
  currency: Iso4217CurrencyCode7::CRC,
  year_to_date: 12.52,
  percent: 45.04,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

