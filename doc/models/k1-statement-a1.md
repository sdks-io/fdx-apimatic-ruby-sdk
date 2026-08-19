
# K1 Statement A1

Form 1065 Schedule K-1 Statement A, Qualified Business Income (QBI) Pass-Through Entity Reporting

*This model accepts additional fields of type Object.*

## Structure

`K1StatementA1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `qbi_items` | [`Array[K1StatementAQualifiedBusinessIncomeQbiPartnerSpecificItems]`](../../doc/models/k1-statement-a-qualified-business-income-qbi-partner-specific-items.md) | Optional | Qualified Business Income (QBI) or qualified Publicly Traded Partnership (PTP) items subject to partner-specific determinations |
| `reit_dividends` | `Float` | Optional | Qualified Real Estate Investment Trust (REIT) dividends |
| `self_employed_health_insurance` | `Float` | Optional | Self-employed health insurance deduction allocable to Qualified Business Income (QBI) |
| `self_employed_retirement` | `Float` | Optional | Self-employed retirement deduction allocable to Qualified Business Income (QBI) |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
k_1_statement_a1 = K1StatementA1.new(
  qbi_items: [
    K1StatementAQualifiedBusinessIncomeQbiPartnerSpecificItems.new(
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
  reit_dividends: 33.76,
  self_employed_health_insurance: 165.84,
  self_employed_retirement: 89.32,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

