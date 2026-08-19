
# Bond Security Entity

A Bond held on an investment account

*This model accepts additional fields of type Object.*

## Structure

`BondSecurityEntity`

## Inherits From

[`DebtSecurityEntity`](../../doc/models/debt-security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `face_value` | `Float` | Optional | Face value at the time of data retrieved |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bond_security_entity = BondSecurityEntity.new(
  face_value: 203.56,
  par_value: 174.38,
  debt_type: DebtType2::COUPON,
  debt_class: DebtClass2::OTHER,
  coupon_rate: 72.78,
  coupon_date: Date.iso8601('2016-03-13'),
  security_category: 'Bond Security entity',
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

