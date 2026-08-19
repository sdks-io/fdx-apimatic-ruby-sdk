
# Customer Name Entity 2

Name of the merchant used to execute the payment

*This model accepts additional fields of type Object.*

## Structure

`CustomerNameEntity2`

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
customer_name_entity2 = CustomerNameEntity2.new(
  first: 'first4',
  middle: 'middle4',
  last: 'last2',
  suffix: 'suffix2',
  prefix: 'prefix6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

