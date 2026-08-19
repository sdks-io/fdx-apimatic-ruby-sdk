
# K1 Alternative Minimum Tax Drilling

Supplemental Alternative Minimum Tax Information for Oil and Gas or Geothermal drilling for Form 1065 Schedule K-1 box 17 or Form 1120-S Schedule K-1 box 15

*This model accepts additional fields of type Object.*

## Structure

`K1AlternativeMinimumTaxDrilling`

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
k_1_alternative_minimum_tax_drilling = K1AlternativeMinimumTaxDrilling.new(
  gross_income: 62.6,
  deductions: 87.06,
  excess_idc: 206.56,
  excess_depletion: 113.7,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

