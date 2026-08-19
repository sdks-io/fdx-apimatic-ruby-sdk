
# Transfer Entity

A single transfer of money. Refer to Transfers for a list of multiple transfers.

*This model accepts additional fields of type Object.*

## Structure

`TransferEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transfer_id` | `String` | Optional | Client generated, long-term persistent identity of the transfer action. This ID should be maintained and returned by institution. Cannot be changed and should be omitted from an update request<br><br>**Constraints**: *Maximum Length*: `256` |
| `from_account_id` | `String` | Optional | Long-term persistent identity of the source account<br><br>**Constraints**: *Maximum Length*: `256` |
| `to_account_id` | `String` | Optional | Long-term persistent identity of the destination account<br><br>**Constraints**: *Maximum Length*: `256` |
| `amount` | `Float` | Optional | Positive amount of money to be transferred |
| `memo` | `String` | Optional | User-entered reason for transfer<br><br>**Constraints**: *Maximum Length*: `255` |
| `payment_details` | [`PaymentDetailsEntity4`](../../doc/models/payment-details-entity-4.md) | Optional | Payment details |
| `due_date` | `Date` | Optional | Desired date when the funds should be credited in the destination account |
| `reference_id` | `String` | Optional | Long-term persistent identifier for transfer attempt<br><br>**Constraints**: *Maximum Length*: `256` |
| `status` | [`PaymentStatus1`](../../doc/models/payment-status-1.md) | Optional | CANCELLED, FAILED, NOFUNDS, PROCESSED, PROCESSING, SCHEDULED |
| `transfer_time` | `DateTime` | Optional | Date of transfer attempt |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transfer_entity = TransferEntity.new(
  transfer_id: 'transferId0',
  from_account_id: 'fromAccountId6',
  to_account_id: 'toAccountId8',
  amount: 103.44,
  memo: 'memo6',
  due_date: Date.iso8601('2021-07-15'),
  transfer_time: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

