
# K1 Statement C2

Form 1120-S Schedule K-1 Statement C, Qualified Business Income (QBI) Pass-Through Entity Reporting, Patrons of Specified Agricultural and Horticultural Coooperatives

*This model accepts additional fields of type Object.*

## Structure

`K1StatementC2`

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
k_1_statement_c2 = K1StatementC2.new(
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
  section199_ag_deduction: 248.24,
  self_employed_health_insurance: 60.4,
  self_employed_retirement: 59.56,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

