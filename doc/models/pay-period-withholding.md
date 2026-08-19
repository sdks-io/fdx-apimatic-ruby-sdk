
# Pay Period Withholding

National, regional and local tax withholdings

*This model accepts additional fields of type Object.*

## Structure

`PayPeriodWithholding`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tax_filing_status` | `String` | Required | Tax filing status of the employee for this pay period |
| `country` | [`Iso3166CountryCode5`](../../doc/models/iso-3166-country-code-5.md) | Required | The country for the federal withholding amount |
| `federal_withholdings` | [`Array[FederalTaxWithholding]`](../../doc/models/federal-tax-withholding.md) | Optional | All the various named national / federal withholdings for this pay period |
| `regional_withholdings` | [`Array[RegionalTaxWithholding]`](../../doc/models/regional-tax-withholding.md) | Optional | All the various named regional and/or local withholdings for this pay period |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
pay_period_withholding = PayPeriodWithholding.new(
  tax_filing_status: 'taxFilingStatus8',
  country: Iso3166CountryCode5::PE,
  federal_withholdings: [
    FederalTaxWithholding.new(
      amount: 249.68,
      name: 'name6',
      currency: Iso4217CurrencyCode7::XAF,
      year_to_date: 142.44,
      percent: 200,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    FederalTaxWithholding.new(
      amount: 249.68,
      name: 'name6',
      currency: Iso4217CurrencyCode7::XAF,
      year_to_date: 142.44,
      percent: 200,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  regional_withholdings: [
    RegionalTaxWithholding.new(
      amount: 1.86,
      name: 'name2',
      region: 'region8',
      currency: Iso4217CurrencyCode7::LYD,
      year_to_date: 109.1,
      locality: 'locality8',
      percent: 204.46,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    RegionalTaxWithholding.new(
      amount: 1.86,
      name: 'name2',
      region: 'region8',
      currency: Iso4217CurrencyCode7::LYD,
      year_to_date: 109.1,
      locality: 'locality8',
      percent: 204.46,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    RegionalTaxWithholding.new(
      amount: 1.86,
      name: 'name2',
      region: 'region8',
      currency: Iso4217CurrencyCode7::LYD,
      year_to_date: 109.1,
      locality: 'locality8',
      percent: 204.46,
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

