
# Business Name

Name 1, Name 2

*This model accepts additional fields of type Object.*

## Structure

`BusinessName`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name_1` | `String` | Optional | Name line 1 |
| `name_2` | `String` | Optional | Name line 2 |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
business_name = BusinessName.new(
  name1: 'name14',
  name2: 'name28',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

