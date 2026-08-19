
# Insurance Transaction Entity

An insurance transaction type

*This model accepts additional fields of type Object.*

## Structure

`InsuranceTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction_type` | [`InsuranceTransactionType`](../../doc/models/insurance-transaction-type.md) | Optional | The type of an insurance transaction |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
insurance_transaction_entity = InsuranceTransactionEntity.new(
  transaction_type: InsuranceTransactionType::INTEREST,
  account_id: 'accountId4',
  transaction_id: 'transactionId4',
  posted_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  transaction_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  description: 'description6',
  account_category: 'Insurance Transaction entity',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

