
# Individual Name 7

Name when payee is an individual

*This model accepts additional fields of type Object.*

## Structure

`IndividualName7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first` | `String` | Optional | First name |
| `middle` | `String` | Optional | Middle initial |
| `last` | `String` | Optional | Last name |
| `suffix` | `String` | Optional | Generational or academic suffix |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
individual_name7 = IndividualName7.new(
  first: 'first0',
  middle: 'middle0',
  last: 'last6',
  suffix: 'suffix6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

