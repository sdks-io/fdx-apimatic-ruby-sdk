
# Pension Source Entity

The source of pension funds

*This model accepts additional fields of type Object.*

## Structure

`PensionSourceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `display_name` | `String` | Optional | Name of the source |
| `amount` | `Float` | Optional | Benefit Amount |
| `payment_option` | `String` | Optional | Form of payment |
| `as_of_date` | `Date` | Optional | Date benefit was calculated |
| `frequency` | [`EventFrequency1`](../../doc/models/event-frequency-1.md) | Optional | Defines how often the pension payment repeats |
| `start_date` | `Date` | Optional | Assumed retirement date. As of date amount is payable |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
pension_source_entity = PensionSourceEntity.new(
  display_name: 'displayName6',
  amount: 56.78,
  payment_option: 'paymentOption2',
  as_of_date: Date.iso8601('2021-07-15'),
  frequency: EventFrequency1::FOURWEEKS,
  start_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

