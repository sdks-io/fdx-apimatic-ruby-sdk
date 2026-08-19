
# Individual Name 6

Box g, Employee's previously reported name

*This model accepts additional fields of type Object.*

## Structure

`IndividualName6`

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
individual_name6 = IndividualName6.new(
  first: 'first6',
  middle: 'middle6',
  last: 'last0',
  suffix: 'suffix0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

