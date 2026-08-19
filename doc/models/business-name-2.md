
# Business Name 2

The employer's name

*This model accepts additional fields of type Object.*

## Structure

`BusinessName2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name_1` | `String` | Optional | Name line 1 |
| `name_2` | `String` | Optional | Name line 2 |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
business_name2 = BusinessName2.new(
  name1: 'name12',
  name2: 'name26',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

