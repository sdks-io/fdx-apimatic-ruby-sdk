
# Individual Name

First name, middle initial, last name, suffix fields. Japanese participants should send 'Kana' values in name fields using the character set defined by Zengin (Japanese Banks' Payment Clearing Network)

*This model accepts additional fields of type Object.*

## Structure

`IndividualName`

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
individual_name = IndividualName.new(
  first: 'first6',
  middle: 'middle6',
  last: 'last0',
  suffix: 'suffix0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

