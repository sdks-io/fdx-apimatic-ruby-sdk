
# Foreign Source Dividend Income

Breakdown of foreign dividend income into qualifiedDividends, nonQualifiedDividends and capitalGains

*This model accepts additional fields of type Object.*

## Structure

`ForeignSourceDividendIncome`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | [`Iso3166CountryCode1`](../../doc/models/iso-3166-country-code-1.md) | Optional | Country code |
| `qualified_dividends` | `Float` | Optional | Qualified dividends |
| `non_qualified_dividends` | `Float` | Optional | Non-qualified dividends |
| `capital_gains` | `Float` | Optional | Capital gain distributions |
| `total_dividends` | `Float` | Optional | Total dividends from this foreign source. Optional if it can be calculated from the other three components |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
foreign_source_dividend_income = ForeignSourceDividendIncome.new(
  country: Iso3166CountryCode1::SK,
  qualified_dividends: 227.08,
  non_qualified_dividends: 4.92,
  capital_gains: 217.28,
  total_dividends: 241.8,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

