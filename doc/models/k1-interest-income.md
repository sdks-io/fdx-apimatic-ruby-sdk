
# K1 Interest Income

Form 1065 and 1120-S Schedule K-1 supplemental interest income information

*This model accepts additional fields of type Object.*

## Structure

`K1InterestIncome`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `us_treasury_interest` | `Float` | Optional | Portion of interest income from US Treasury obligations |
| `us_treasury_dividend` | `Float` | Optional | Portion of dividend income from US Treasury obligations |
| `tax_exempt_state_interest` | `Float` | Optional | Portion of municipal bond interest income which is tax exempt from taxpayer's State |
| `private_activity_bond_interest` | `Float` | Optional | Private activity bond interest |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
k_1_interest_income = K1InterestIncome.new(
  us_treasury_interest: 196.12,
  us_treasury_dividend: 125.22,
  tax_exempt_state_interest: 199.58,
  private_activity_bond_interest: 180.62,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

