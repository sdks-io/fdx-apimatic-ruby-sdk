
# Payment for Update Entity 2

The data of the Payment to be updated

*This model accepts additional fields of type Object.*

## Structure

`PaymentForUpdateEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `from_account_id` | `String` | Required | ID of the account used to source funds for payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `to_payee_id` | `String` | Required | ID of the payee to receive funds for the payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `description` | `String` | Optional | The purpose of the payment as provided by consumer or payment-requesting app |
| `amount` | `Float` | Required | Amount for the payment. Must be positive<br><br>**Constraints**: `>= 0` |
| `merchant_account_id` | `String` | Optional | User's account identifier with the merchant |
| `due_date` | `Date` | Required | Date that the funds are scheduled to be delivered |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_for_update_entity2 = PaymentForUpdateEntity2.new(
  from_account_id: 'fromAccountId0',
  to_payee_id: 'toPayeeId4',
  amount: 24.92,
  due_date: Date.iso8601('2021-07-15'),
  description: 'description4',
  merchant_account_id: 'merchantAccountId4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

