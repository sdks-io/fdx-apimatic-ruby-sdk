
# Individual Name 2

Employee's full name

*This model accepts additional fields of type Object.*

## Structure

`IndividualName2`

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
individual_name2 = IndividualName2.new(
  first: 'first2',
  middle: 'middle2',
  last: 'last6',
  suffix: 'suffix6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

