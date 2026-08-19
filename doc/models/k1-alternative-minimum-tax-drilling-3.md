
# K1 Alternative Minimum Tax Drilling 3

Oil and gas amounts included in 1065 K-1 box 17 or 1120-S K-1 box 15

*This model accepts additional fields of type Object.*

## Structure

`K1AlternativeMinimumTaxDrilling3`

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
k_1_alternative_minimum_tax_drilling3 = K1AlternativeMinimumTaxDrilling3.new(
  gross_income: 114.98,
  deductions: 139.44,
  excess_idc: 2.94,
  excess_depletion: 166.08,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

