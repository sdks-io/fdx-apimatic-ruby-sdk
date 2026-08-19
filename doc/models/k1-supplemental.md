
# K1 Supplemental

Supplemental Information for Form 1065 Schedule K-1 (Partnership) and Form 1120-S Schedule K-1 (S Corporation)

*This model accepts additional fields of type Object.*

## Structure

`K1Supplemental`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `foreign_partnership` | `TrueClass \| FalseClass` | Optional | Foreign partnership |
| `farm_activity` | `TrueClass \| FalseClass` | Optional | Self-employment is from a farm activity, for Form 1065 Schedule K-1 Box 14 with code A |
| `other_income` | [`K1OtherIncome1`](../../doc/models/k1-other-income-1.md) | Optional | Schedule K-1 Supplemental Other Income Information |
| `other_deductions` | [`K1OtherDeductions1`](../../doc/models/k1-other-deductions-1.md) | Optional | Schedule K-1 Supplemental Other Deduction Information |
| `alternative_minimum_tax` | [`K1AlternativeMinimumTax1`](../../doc/models/k1-alternative-minimum-tax-1.md) | Optional | Schedule K-1 Supplemental Alternative Minimum Tax Information |
| `interest_income` | [`K1InterestIncome1`](../../doc/models/k1-interest-income-1.md) | Optional | Schedule K-1 Supplemental Interest Income Information |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
k_1_supplemental = K1Supplemental.new(
  foreign_partnership: false,
  farm_activity: false,
  other_income: K1OtherIncome1.new(
    remic_taxable_income: 57.26,
    remic_excess_inclusion: 175.28,
    remic_section212: 61.8,
    recoveries: 182.22,
    gambling_winnings: 220.58,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  other_deductions: K1OtherDeductions1.new(
    taxes: 51.14,
    miscellaneous: 73.4,
    retirement_plan_payments: 222.02,
    plan_type: RetirementPlanType2::TRADITIONAL_IRA,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  alternative_minimum_tax: K1AlternativeMinimumTax1.new(
    leased_property_depreciation: 128.46,
    real_property_depreciation: 97.94,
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
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

