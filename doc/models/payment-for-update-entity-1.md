
# Payment for Update Entity 1

The data of the Payment to be scheduled

*This model accepts additional fields of type Object.*

## Structure

`PaymentForUpdateEntity1`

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
payment_for_update_entity1 = PaymentForUpdateEntity1.new(
  from_account_id: 'fromAccountId6',
  to_payee_id: 'toPayeeId0',
  amount: 36.94,
  due_date: Date.iso8601('2021-07-15'),
  description: 'description2',
  merchant_account_id: 'merchantAccountId0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

