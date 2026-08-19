
# K1 Interest Income 1

Schedule K-1 Supplemental Interest Income Information

*This model accepts additional fields of type Object.*

## Structure

`K1InterestIncome1`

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
k_1_interest_income1 = K1InterestIncome1.new(
  us_treasury_interest: 181.8,
  us_treasury_dividend: 110.9,
  tax_exempt_state_interest: 185.26,
  private_activity_bond_interest: 166.3,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

