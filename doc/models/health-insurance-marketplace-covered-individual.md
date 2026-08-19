
# Health Insurance Marketplace Covered Individual

Used on Form 1095-A Part II

*This model accepts additional fields of type Object.*

## Structure

`HealthInsuranceMarketplaceCoveredIndividual`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Covered individual name |
| `tin` | `String` | Optional | Covered individual SSN |
| `date_of_birth` | `Date` | Optional | Covered individual date of birth |
| `policy_start_date` | `Date` | Optional | Coverage start date |
| `policy_termination_date` | `Date` | Optional | Coverage termination date |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
health_insurance_marketplace_covered_individual = HealthInsuranceMarketplaceCoveredIndividual.new(
  name: 'name8',
  tin: 'tin8',
  date_of_birth: Date.iso8601('2021-07-15'),
  policy_start_date: Date.iso8601('2021-07-15'),
  policy_termination_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

