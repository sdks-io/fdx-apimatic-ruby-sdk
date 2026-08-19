
# Mutual Fund Security Entity

A mutual fund

*This model accepts additional fields of type Object.*

## Structure

`MutualFundSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mutual_fund_type` | [`MutualFundType2`](../../doc/models/mutual-fund-type-2.md) | Optional | Mutual fund type. One of OPENEND, CLOSEEND, OTHER |
| `units_street` | `Float` | Optional | Units in the FI's street name, positive quantity |
| `units_user` | `Float` | Optional | Units in user's name directly, positive quantity |
| `reinvest_dividends` | `TrueClass \| FalseClass` | Optional | Reinvest dividends |
| `reinvest_capital_gains` | `TrueClass \| FalseClass` | Optional | Reinvest capital gains |
| `myield` | `Float` | Optional | Current yield reported as portion of the fund's assets |
| `yield_as_of_date` | `Date` | Optional | As-of date for yield value |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
mutual_fund_security_entity = MutualFundSecurityEntity.new(
  mutual_fund_type: MutualFundType2::OTHER,
  units_street: 8.24,
  units_user: 201.84,
  reinvest_dividends: false,
  reinvest_capital_gains: false,
  yield_as_of_date: Date.iso8601('2021-07-15'),
  security_category: 'Mutual Fund Security entity',
  fi_attributes: [
    FiAttributeEntity.new(
      name: 'name6',
      value: 'value8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    FiAttributeEntity.new(
      name: 'name6',
      value: 'value8',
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

