
# K1 Other Deductions 1

Schedule K-1 Supplemental Other Deduction Information

*This model accepts additional fields of type Object.*

## Structure

`K1OtherDeductions1`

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
k_1_other_deductions1 = K1OtherDeductions1.new(
  taxes: 127,
  miscellaneous: 149.26,
  retirement_plan_payments: 146.16,
  plan_type: RetirementPlanType2::MONEY_PURCHASE_PLAN,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

