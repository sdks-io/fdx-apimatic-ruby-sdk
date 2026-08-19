
# Us Government Security Income 1

Details of dividend income portion earned from a US government security

*This model accepts additional fields of type Object.*

## Structure

`UsGovernmentSecurityIncome1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agency_type` | [`UsAgencyType2`](../../doc/models/us-agency-type-2.md) | Optional | US agency type |
| `percent` | `Float` | Optional | Percent of total dividend from this fund or security, required if amount not given |
| `amount` | `Float` | Optional | Amount of agency interest for this fund or security. Omit field for amount to be computed by recipient from returned percent value |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
us_government_security_income1 = UsGovernmentSecurityIncome1.new(
  agency_type: UsAgencyType2::FEDERAL_FARM_CREDIT,
  percent: 199.44,
  amount: 249.12,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

