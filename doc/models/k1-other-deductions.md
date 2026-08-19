
# K1 Other Deductions

Supplemental Other Deduction Information for Form 1065 Schedule K-1 box 13 or Form 1120-S Schedule K-1 box 12

*This model accepts additional fields of type Object.*

## Structure

`K1OtherDeductions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `taxes` | `Float` | Optional | Other taxes included in 1065 K-1 box 13 or 1120-S K-1 box 12 |
| `miscellaneous` | `Float` | Optional | Other miscellaneous deductions included in 1065 K-1 box 13 or 1120-S K-1 box 12 |
| `retirement_plan_payments` | `Float` | Optional | Retirement plan payments included in 1065 K-1 box 13 or 1120-S K-1 box 12 |
| `plan_type` | [`RetirementPlanType2`](../../doc/models/retirement-plan-type-2.md) | Optional | Retirement plan type for 1065 K-1 box 13 or 1120-S K-1 box 12 |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
k_1_other_deductions = K1OtherDeductions.new(
  taxes: 139.2,
  miscellaneous: 161.46,
  retirement_plan_payments: 133.96,
  plan_type: RetirementPlanType2::TRADITIONAL_IRA,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

