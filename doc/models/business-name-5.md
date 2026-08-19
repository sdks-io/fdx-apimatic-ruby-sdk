
# Business Name 5

Name when payee is a merchant, typically a business from which goods or services are rendered

*This model accepts additional fields of type Object.*

## Structure

`BusinessName5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name_1` | `String` | Optional | Name line 1 |
| `name_2` | `String` | Optional | Name line 2 |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
business_name5 = BusinessName5.new(
  name1: 'name16',
  name2: 'name20',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

