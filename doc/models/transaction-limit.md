
# Transaction Limit

The various size limits on account transaction amounts

*This model accepts additional fields of type Object.*

## Structure

`TransactionLimit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `maximum_amount` | `Float` | Optional | The maximum amount which is permitted for a single transaction of this type |
| `type` | [`DepositTransactionType1`](../../doc/models/deposit-transaction-type-1.md) | Optional | The type of transaction restricted by this limit, such as ATMWITHDRAWAL, BILLPAYMENT, CASHIERSCHECK, PERSONTOPERSON |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transaction_limit = TransactionLimit.new(
  maximum_amount: 73.46,
  type: DepositTransactionType1::POSCREDIT,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

