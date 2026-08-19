
# Offer of Health Insurance Coverage

Health insurance coverage offer for part II of IRS Form 1095-C

*This model accepts additional fields of type Object.*

## Structure

`OfferOfHealthInsuranceCoverage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `coverage_code` | `String` | Optional | Offer of Coverage (enter required code) |
| `required_contribution` | `Float` | Optional | Employee required contribution |
| `section_4980_h_code` | `String` | Optional | Section 4980H Safe Harbor and Other Relief (enter code) |
| `postal_code` | `String` | Optional | Box 17, ZIP Code<br><br>**Constraints**: *Maximum Length*: `10` |
| `month` | [`CoverageMonth1`](../../doc/models/coverage-month-1.md) | Optional | Month |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
offer_of_health_insurance_coverage = OfferOfHealthInsuranceCoverage.new(
  coverage_code: 'coverageCode0',
  required_contribution: 69.9,
  section4980_h_code: 'section4980HCode6',
  postal_code: 'postalCode0',
  month: CoverageMonth1::NOVEMBER,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

