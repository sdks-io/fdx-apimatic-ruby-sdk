
# Recurring Payment Duration Entity 2

Defines how long the payment repeats for

*This model accepts additional fields of type Object.*

## Structure

`RecurringPaymentDurationEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`RecurringPaymentDurationType2`](../../doc/models/recurring-payment-duration-type-2.md) | Required | Type of duration |
| `number_of_times` | `Float` | Optional | Maximum number of times a payment is to be sent. Required if type is set to NUMBEROFTIMES |
| `end_date` | `Date` | Optional | Last date when a payment is to be sent. Required if type is set to ENDDATE |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recurring_payment_duration_entity2 = RecurringPaymentDurationEntity2.new(
  type: RecurringPaymentDurationType2::NOEND,
  number_of_times: 109.72,
  end_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

