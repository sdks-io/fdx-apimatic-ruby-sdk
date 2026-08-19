
# Scheduled Payment Entity

A payment scheduled on the account

*This model accepts additional fields of type Object.*

## Structure

`ScheduledPaymentEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Optional | Total payment due or next payment due. Monthly payment due for loans |
| `date` | `Date` | Optional | The date that the payment is due |
| `type` | [`ScheduledPaymentType2`](../../doc/models/scheduled-payment-type-2.md) | Optional | Type of payment (`AUTOPAY`, `ONE_TIME`, `REPEATING`) |
| `pay_to_principal` | `TrueClass \| FalseClass` | Optional | Whether payment is applied to principal or not |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
scheduled_payment_entity = ScheduledPaymentEntity.new(
  amount: 25.24,
  date: Date.iso8601('2021-07-15'),
  type: ScheduledPaymentType2::ONE_TIME,
  pay_to_principal: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

