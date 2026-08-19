
# K1 Statement C

Form 1065 and 1120-S Schedule K-1 Statement C, Qualified Business Income (QBI) Pass-Through Entity Reporting, Patrons of Specified Agricultural and Horticultural Coooperatives. Partnership and Partner information for Statement C is found on the Schedule K-1

*This model accepts additional fields of type Object.*

## Structure

`K1StatementC`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `qbi_items` | [`Array[K1StatementCQualifiedBusinessIncomeQbiPartnerSpecificItems]`](../../doc/models/k1-statement-c-qualified-business-income-qbi-partner-specific-items.md) | Optional | Qualified Business Income (QBI) items allocable to qualified payments subject to partner-specific determinations |
| `section_199_ag_deduction` | `Float` | Optional | Section 199A(g) deduction |
| `self_employed_health_insurance` | `Float` | Optional | Self-employed health insurance deduction allocable to Qualified Business Income (QBI) |
| `self_employed_retirement` | `Float` | Optional | Self-employed retirement deduction allocable to Qualified Business Income (QBI) |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
k_1_statement_c = K1StatementC.new(
  qbi_items: [
    K1StatementCQualifiedBusinessIncomeQbiPartnerSpecificItems.new(
      business_description: 'businessDescription2',
      publicly_traded_partnership: false,
      aggregated: false,
      specified_service_business: false,
      ordinary_income: 90.38,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    K1StatementCQualifiedBusinessIncomeQbiPartnerSpecificItems.new(
      business_description: 'businessDescription2',
      publicly_traded_partnership: false,
      aggregated: false,
      specified_service_business: false,
      ordinary_income: 90.38,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  section199_ag_deduction: 50.28,
  self_employed_health_insurance: 2.36,
  self_employed_retirement: 1.52,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

