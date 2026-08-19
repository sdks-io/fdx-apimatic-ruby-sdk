
# Security Entity

A base Security entity which defines the type of this security

*This model accepts additional fields of type Object.*

## Structure

`SecurityEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `security_category` | `String` | Optional | - |
| `fi_attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
security_entity = BondSecurityEntity.new(
  face_value: 51.6,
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

