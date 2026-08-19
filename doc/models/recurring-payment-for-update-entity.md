
# Recurring Payment for Update Entity

Used to create or update a recurring payment. Financial institution is free to adjust the payment date to accommodate weekends and holidays

*This model accepts additional fields of type Object.*

## Structure

`RecurringPaymentForUpdateEntity`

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
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recurring_payment_for_update_entity = RecurringPaymentForUpdateEntity.new(
  frequency: EventFrequency3::FOURWEEKS,
  from_account_id: 'fromAccountId0',
  to_payee_id: 'toPayeeId4',
  amount: 25.72,
  due_date: Date.iso8601('2021-07-15'),
  duration: RecurringPaymentDurationEntity2.new(
    type: RecurringPaymentDurationType2::NOEND,
    number_of_times: 181.2,
    end_date: Date.iso8601('2016-03-13'),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  description: 'description4',
  merchant_account_id: 'merchantAccountId4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

