
# Us Government Security Income

Details of dividend income portion earned from a US government security

*This model accepts additional fields of type Object.*

## Structure

`UsGovernmentSecurityIncome`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `security_name` | `String` | Optional | Name of fund or security |
| `total_dividends` | `Float` | Optional | Total dividends from this fund |
| `agency_incomes` | [`Array[UsGovernmentSecurityIncome1]`](../../doc/models/us-government-security-income-1.md) | Optional | Details of dividend income portion earned from a US government security |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
us_government_security_income = UsGovernmentSecurityIncome.new(
  security_name: 'securityName0',
  total_dividends: 246.56,
  agency_incomes: [
    UsGovernmentSecurityIncome1.new(
      agency_type: UsAgencyType2::FEDERAL_FARM_CREDIT,
      percent: 28.6,
      amount: 78.28,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

