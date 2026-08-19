
# Recurring Payment Entity Error Exception

A recurring payment. Financial institution is free to adjust the payment date to accommodate weekends and holidays

*This model accepts additional fields of type Object.*

## Structure

`RecurringPaymentEntityErrorException`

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
begin
  # make the API call
rescue RecurringPaymentEntityErrorException => e
  puts "Caught RecurringPaymentEntityErrorException: #{e.message}"
end
```

