
# Health Insurance Covered Individual

Used on Form 1095-B Part IV and Form 1095-C Part III

*This model accepts additional fields of type Object.*

## Structure

`HealthInsuranceCoveredIndividual`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | [`IndividualName5`](../../doc/models/individual-name-5.md) | Optional | Name of responsible individual |
| `tin` | `String` | Optional | Social security number or other TIN |
| `date_of_birth` | `Date` | Optional | Date of birth |
| `covered_all_12_months` | `TrueClass \| FalseClass` | Optional | Covered all 12 months |
| `covered_months` | [`Array[MonthAbbreviation]`](../../doc/models/month-abbreviation.md) | Optional | Months covered |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
health_insurance_covered_individual = HealthInsuranceCoveredIndividual.new(
  name: IndividualName5.new(
    first: 'first6',
    middle: 'middle6',
    last: 'last0',
    suffix: 'suffix0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  tin: 'tin6',
  date_of_birth: Date.iso8601('2021-07-15'),
  covered_all12_months: false,
  covered_months: [
    MonthAbbreviation::OCT
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

