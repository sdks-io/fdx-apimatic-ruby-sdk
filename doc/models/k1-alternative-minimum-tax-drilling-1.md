
# K1 Alternative Minimum Tax Drilling 1

Geothermal amounts included in 1065 K-1 box 17 or 1120-S K-1 box 15

*This model accepts additional fields of type Object.*

## Structure

`K1AlternativeMinimumTaxDrilling1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `gross_income` | `Float` | Optional | Oil and gas or Geothermal gross income included in 1065 K-1 box 17 or 1120-S K-1 box 15 |
| `deductions` | `Float` | Optional | Oil and gas or Geothermal deductions included in 1065 K-1 box 17 or 1120-S K-1 box 15 |
| `excess_idc` | `Float` | Optional | Oil and gas or Geothermal excess Intangible Drilling Costs (IDC) included in 1065 K-1 box 17 or 1120-S K-1 box 15 |
| `excess_depletion` | `Float` | Optional | Oil and gas excess depletion included in 1065 K-1 box 17 or 1120-S K-1 box 15 |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
k_1_alternative_minimum_tax_drilling1 = K1AlternativeMinimumTaxDrilling1.new(
  gross_income: 65.38,
  deductions: 166.16,
  excess_idc: 209.34,
  excess_depletion: 139.52,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

