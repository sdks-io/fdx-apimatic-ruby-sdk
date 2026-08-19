
# Recurring Payment Duration Entity

Describes a payment's duration

*This model accepts additional fields of type Object.*

## Structure

`RecurringPaymentDurationEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`RecurringPaymentDurationType2`](../../doc/models/recurring-payment-duration-type-2.md) | Required | Type of duration |
| `number_of_times` | `Float` | Optional | Maximum number of times a payment is to be sent. Required if type is set to NUMBEROFTIMES |
| `end_date` | `Date` | Optional | Last date when a payment is to be sent. Required if type is set to ENDDATE |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recurring_payment_duration_entity = RecurringPaymentDurationEntity.new(
  type: RecurringPaymentDurationType2::NOEND,
  number_of_times: 226.3,
  end_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

