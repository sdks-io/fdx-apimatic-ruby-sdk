
# Commercial Transaction Entity

A transaction on a commercial account type

*This model accepts additional fields of type Object.*

## Structure

`CommercialTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `immediate_available_balance` | `Float` | Optional | Immediate available balance |
| `next_day_available_balance` | `Float` | Optional | Next day available balance |
| `two_days_plus_available_balance` | `Float` | Optional | Two days plus available balance |
| `reference_bank_id` | `String` | Optional | Reference bank id |
| `reference_branch_id` | `String` | Optional | Reference branch id |
| `reference_customer_id` | `String` | Optional | Reference customer id |
| `commercial_code` | [`CommercialCodeEntity1`](../../doc/models/commercial-code-entity-1.md) | Optional | The code for a specific treasury management defined field |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
commercial_transaction_entity = CommercialTransactionEntity.new(
  immediate_available_balance: 37.84,
  next_day_available_balance: 59.62,
  two_days_plus_available_balance: 213.6,
  reference_bank_id: 'referenceBankId0',
  reference_branch_id: 'referenceBranchId4',
  account_id: 'accountId4',
  transaction_id: 'transactionId4',
  posted_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  transaction_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  description: 'description6',
  account_category: 'Commercial Transaction entity',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

