
# Contribution Entity

Contribution information to an investment account

*This model accepts additional fields of type Object.*

## Structure

`ContributionEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `security_id` | `String` | Optional | Unique identifier of security |
| `security_id_type` | [`SecurityIdType1`](../../doc/models/security-id-type-1.md) | Optional | CINS, CMC, CME, CUSIP, ISIN, ITSA, NASDAQ, SEDOL, SICC, VALOR, WKN |
| `employer_match_percentage` | `Float` | Optional | Employer contribution match percentage |
| `employer_match_amount` | `Float` | Optional | Employer contribution match amount |
| `employee_pre_tax_amount` | `Float` | Optional | Employee pre-tax contribution amount |
| `employee_pre_tax_percentage` | `Float` | Optional | Employee pre-tax contribution percentage |
| `employee_after_tax_amount` | `Float` | Optional | Employee after tax contribution amount |
| `employee_after_tax_percentage` | `Float` | Optional | Employee after tax contribution percentage |
| `employee_roth_tax_amount` | `Float` | Optional | Employee Roth contribution amount |
| `employee_roth_tax_percentage` | `Float` | Optional | Employee Roth contribution percentage |
| `employee_defer_pre_tax_amount` | `Float` | Optional | Employee defer pre-tax contribution match amount |
| `employee_defer_pre_tax_percentage` | `Float` | Optional | Employee defer pre-tax contribution match percentage |
| `employee_year_to_date` | `Float` | Optional | Employee total year to date contribution |
| `employer_year_to_date` | `Float` | Optional | Employer total year to date contribution |
| `rollover_contribution_percentage` | `Float` | Optional | Rollover contribution percentage |
| `rollover_contribution_amount` | `Float` | Optional | Rollover contribution Amount |
| `catch_up_contribution` | `TrueClass \| FalseClass` | Optional | If true, indicates that this is a catch up contribution |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
contribution_entity = ContributionEntity.new(
  security_id: 'securityId8',
  security_id_type: SecurityIdType1::CME,
  employer_match_percentage: 148.26,
  employer_match_amount: 72.5,
  employee_pre_tax_amount: 194.78,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

