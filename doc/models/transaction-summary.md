
# Transaction Summary

Summary data elements for a financial transaction

*This model accepts additional fields of type Object.*

## Structure

`TransactionSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | Corresponds to AccountId in Account<br><br>**Constraints**: *Maximum Length*: `256` |
| `transaction_id` | `String` | Optional | Long term persistent identity of the transaction (unique to account)<br><br>**Constraints**: *Maximum Length*: `256` |
| `posted_timestamp` | `DateTime` | Optional | The date and time that the transaction was posted to the account. If not provided then TransactionTimestamp can be used as PostedTimeStamp |
| `transaction_timestamp` | `DateTime` | Optional | The date and time that the transaction was added to the server backend systems |
| `description` | `String` | Optional | The description of the transaction, such as information about a merchant's name or place of business in a manner that is user friendly and accessible to the customer. Detailed information on a payee, such as address, can be sent in `transactionPayee` |
| `transaction_payee` | [`TransactionPayeeEntity3`](../../doc/models/transaction-payee-entity-3.md) | Optional | The merchant or individual payee who was involved in the transaction |
| `debit_credit_memo` | [`DebitCreditMemo2`](../../doc/models/debit-credit-memo-2.md) | Optional | DEBIT, CREDIT, MEMO |
| `status` | [`TransactionStatus2`](../../doc/models/transaction-status-2.md) | Optional | PENDING, MEMO, POSTED, AUTHORIZATION |
| `amount` | `Float` | Optional | The amount of money in the account currency |
| `reward` | [`TransactionRewardEntity`](../../doc/models/transaction-reward-entity.md) | Optional | Rewards earned with this transaction. If data provider does not have rewards data available alongside full Transaction details, instead of including in full `/transactions` response this can be returned as part of `/reward-transactions` endpoint. Deprecated in v6.5 to be replaced by array property `rewards` in next major version v7.0 |
| `rewards` | [`Array[TransactionRewardEntity]`](../../doc/models/transaction-reward-entity.md) | Optional | Array of rewards earned or adjusted with this transaction. If data provider does not have rewards data available alongside full Transaction details, instead of including in full `/transactions` response this can be returned as part of `/reward-transactions` endpoint |
| `fi_attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | Links (unique to this transaction) used to retrieve full transaction details or images of checks or transaction receipts |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transaction_summary = TransactionSummary.new(
  account_id: 'accountId2',
  transaction_id: 'transactionId2',
  posted_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  transaction_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  description: 'description2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

