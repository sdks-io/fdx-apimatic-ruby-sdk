
# Transfer for Create Entity 2

The data of the transfer to be updated

*This model accepts additional fields of type Object.*

## Structure

`TransferForCreateEntity2`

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
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transfer_for_create_entity2 = TransferForCreateEntity2.new(
  transfer_id: 'transferId8',
  from_account_id: 'fromAccountId4',
  to_account_id: 'toAccountId0',
  amount: 26.52,
  memo: 'memo4',
  due_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

