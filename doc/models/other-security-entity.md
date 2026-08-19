
# Other Security Entity

Any other kind of security

*This model accepts additional fields of type Object.*

## Structure

`OtherSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type_description` | `String` | Optional | Description of other security |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
other_security_entity = OtherSecurityEntity.new(
  type_description: 'typeDescription2',
  security_category: 'Other Security entity',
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

