
# Recurring Payment Entity

A recurring payment. Financial institution is free to adjust the payment date to accommodate weekends and holidays

*This model accepts additional fields of type Object.*

## Structure

`RecurringPaymentEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `frequency` | [`EventFrequency3`](../../doc/models/event-frequency-3.md) | Required | Defines how often the payment repeats |
| `duration` | [`RecurringPaymentDurationEntity2`](../../doc/models/recurring-payment-duration-entity-2.md) | Optional | Defines how long the payment repeats for |
| `from_account_id` | `String` | Required | ID of the account used to source funds for payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `to_payee_id` | `String` | Required | ID of the payee to receive funds for the payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `description` | `String` | Optional | The purpose of the payment as provided by consumer or payment-requesting app |
| `amount` | `Float` | Required | Amount for the payment. Must be positive<br><br>**Constraints**: `>= 0` |
| `merchant_account_id` | `String` | Optional | User's account identifier with the merchant |
| `due_date` | `Date` | Required | Date that the funds are scheduled to be delivered |
| `recurring_payment_id` | `String` | Optional | Uniquely identifies a recurring payment. Used within the API to reference a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `scheduled_timestamp` | `DateTime` | Optional | When the recurring payment was scheduled |
| `cancelled_timestamp` | `DateTime` | Optional | When the recurring payment was cancelled |
| `processed_timestamp` | `DateTime` | Optional | When the last payment executed |
| `failed_timestamp` | `DateTime` | Optional | When the recurring payment failed |
| `status` | [`RecurringPaymentStatus2`](../../doc/models/recurring-payment-status-2.md) | Required | Defines the status of the recurring payment |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recurring_payment_entity = RecurringPaymentEntity.new(
  frequency: EventFrequency3::QUARTERLY,
  from_account_id: 'fromAccountId4',
  to_payee_id: 'toPayeeId8',
  amount: 26.18,
  due_date: Date.iso8601('2021-07-15'),
  status: RecurringPaymentStatus2::CANCELLED,
  duration: RecurringPaymentDurationEntity2.new(
    type: RecurringPaymentDurationType2::NOEND,
    number_of_times: 181.2,
    end_date: Date.iso8601('2016-03-13'),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  description: 'description0',
  merchant_account_id: 'merchantAccountId8',
  recurring_payment_id: 'recurringPaymentId2',
  scheduled_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  cancelled_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  processed_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  failed_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

