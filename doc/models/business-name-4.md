
# Business Name 4

Business issuer or recipient name

*This model accepts additional fields of type Object.*

## Structure

`BusinessName4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name_1` | `String` | Optional | Name line 1 |
| `name_2` | `String` | Optional | Name line 2 |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
business_name4 = BusinessName4.new(
  name1: 'name10',
  name2: 'name24',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

