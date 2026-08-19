
# Digital Asset Security Entity

A Digital Asset held on an investment account

*This model accepts additional fields of type Object.*

## Structure

`DigitalAssetSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `digital_units` | `String` | Optional | Specify units to full precision with unlimited digits after decimal point |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
digital_asset_security_entity = DigitalAssetSecurityEntity.new(
  digital_units: 'digitalUnits2',
  security_category: 'Digital Asset Security entity',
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

