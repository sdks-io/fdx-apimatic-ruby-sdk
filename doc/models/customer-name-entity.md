
# Customer Name Entity

The name of an individual in their role as a customer. Japanese participants should send 'Kana' values in name fields using the character set defined by Zengin (Japanese Banks' Payment Clearing Network)

*This model accepts additional fields of type Object.*

## Structure

`CustomerNameEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first` | `String` | Optional | First name |
| `middle` | `String` | Optional | Middle initial |
| `last` | `String` | Optional | Last name |
| `suffix` | `String` | Optional | Generational or academic suffix |
| `prefix` | `String` | Optional | Name prefix, e.g. Mr. |
| `company` | `String` | Optional | Company name |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
customer_name_entity = CustomerNameEntity.new(
  first: 'first2',
  middle: 'middle2',
  last: 'last4',
  suffix: 'suffix4',
  prefix: 'prefix4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

