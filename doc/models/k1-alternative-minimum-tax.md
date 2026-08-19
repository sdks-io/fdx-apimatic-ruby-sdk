
# K1 Alternative Minimum Tax

Form 1065 and 1120-S Schedule K-1 supplemental alternative minimum tax information

*This model accepts additional fields of type Object.*

## Structure

`K1AlternativeMinimumTax`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `leased_property_depreciation` | `Float` | Optional | Leased personal property - accelerated depreciation pre-1987 amounts included in 1065 K-1 box 17 or 1120-S K-1 box 15 |
| `real_property_depreciation` | `Float` | Optional | Real property - accelerated depreciation pre-1987 amounts included in 1065 K-1 box 17 or 1120-S K-1 box 15 |
| `oil_and_gas` | [`K1AlternativeMinimumTaxDrilling3`](../../doc/models/k1-alternative-minimum-tax-drilling-3.md) | Optional | Oil and gas amounts included in 1065 K-1 box 17 or 1120-S K-1 box 15 |
| `geothermal` | [`K1AlternativeMinimumTaxDrilling1`](../../doc/models/k1-alternative-minimum-tax-drilling-1.md) | Optional | Geothermal amounts included in 1065 K-1 box 17 or 1120-S K-1 box 15 |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
k_1_alternative_minimum_tax = K1AlternativeMinimumTax.new(
  leased_property_depreciation: 54.98,
  real_property_depreciation: 171.42,
  oil_and_gas: K1AlternativeMinimumTaxDrilling3.new(
    gross_income: 169.94,
    deductions: 194.4,
    excess_idc: 57.9,
    excess_depletion: 221.04,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  geothermal: K1AlternativeMinimumTaxDrilling1.new(
    gross_income: 190.14,
    deductions: 214.6,
    excess_idc: 78.1,
    excess_depletion: 241.24,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

