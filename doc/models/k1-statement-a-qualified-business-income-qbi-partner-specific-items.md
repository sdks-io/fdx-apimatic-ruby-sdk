
# K1 Statement a Qualified Business Income Qbi Partner Specific Items

Form 1065 and 1120-S Schedule K-1 Statement A Qualified Business Income (QBI) or qualified Publicly Traded Partnership (PTP) items subject to partner-specific determinations

*This model accepts additional fields of type Object.*

## Structure

`K1StatementAQualifiedBusinessIncomeQbiPartnerSpecificItems`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `business_description` | `String` | Optional | Business description |
| `publicly_traded_partnership` | `TrueClass \| FalseClass` | Optional | Publicly Traded Partnership (PTP) checkbox |
| `aggregated` | `TrueClass \| FalseClass` | Optional | Aggregated checkbox |
| `specified_service_business` | `TrueClass \| FalseClass` | Optional | Specified Service Trade or Business (SSTB) checkbox |
| `ordinary_income` | `Float` | Optional | Ordinary business income (loss) |
| `rental_income` | `Float` | Optional | Rental income (loss) |
| `royalty_income` | `Float` | Optional | Royalty income (loss) |
| `section_1231_gain` | `Float` | Optional | Section 1231 gain (loss) |
| `other_income` | `Float` | Optional | Other income (loss) |
| `section_179_deduction` | `Float` | Optional | Section 179 deduction |
| `other_deductions` | `Float` | Optional | Other deductions |
| `w_2_wages` | `Float` | Optional | Section 199A wages paid |
| `qualified_property_ubia` | `Float` | Optional | Unadjusted Basis Immediately After Acquisition (UBIA) of qualified property |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
k_1_statement_a_qualified_business_income_qbi_partner_specific_items = K1StatementAQualifiedBusinessIncomeQbiPartnerSpecificItems.new(
  business_description: 'businessDescription2',
  publicly_traded_partnership: false,
  aggregated: false,
  specified_service_business: false,
  ordinary_income: 48.32,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

