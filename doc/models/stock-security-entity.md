
# Stock Security Entity

A stock security

*This model accepts additional fields of type Object.*

## Structure

`StockSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `units_street` | `Float` | Optional | The units in the FI's street name as a positive quantity |
| `units_user` | `Float` | Optional | The units in user's name directly as a positive quantity |
| `reinvest_dividends` | `TrueClass \| FalseClass` | Optional | Selection to reinvest dividends |
| `stock_type` | [`StockType2`](../../doc/models/stock-type-2.md) | Optional | COMMON, PREFERRED, CONVERTIBLE, OTHER |
| `myield` | `Float` | Optional | The current yield |
| `yield_as_of_date` | `Date` | Optional | Yield as-of date |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
stock_security_entity = StockSecurityEntity.new(
  units_street: 224.04,
  units_user: 242.04,
  reinvest_dividends: false,
  stock_type: StockType2::OTHER,
  myield: 61.66,
  yield_as_of_date: Date.iso8601('2021-07-15'),
  security_category: 'Stock Security entity',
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

