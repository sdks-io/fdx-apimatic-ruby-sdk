
# Fi Attribute Entity 1

A single custom key-value pair for a notification. Deprecated in release v6.6 and replaced with `attributes` array

*This model accepts additional fields of type Object.*

## Structure

`FiAttributeEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of attribute |
| `value` | `String` | Optional | Value of attribute |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
fi_attribute_entity1 = FiAttributeEntity1.new(
  name: 'name2',
  value: 'value4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

