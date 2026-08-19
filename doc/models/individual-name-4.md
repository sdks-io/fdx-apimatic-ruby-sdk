
# Individual Name 4

Individual issuer or recipient name

*This model accepts additional fields of type Object.*

## Structure

`IndividualName4`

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
individual_name4 = IndividualName4.new(
  first: 'first4',
  middle: 'middle4',
  last: 'last8',
  suffix: 'suffix8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

