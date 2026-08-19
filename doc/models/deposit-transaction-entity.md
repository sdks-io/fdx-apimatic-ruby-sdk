
# Deposit Transaction Entity

A transaction on a deposit account type

*This model accepts additional fields of type Object.*

## Structure

`DepositTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction_type` | [`DepositTransactionType3`](../../doc/models/deposit-transaction-type-3.md) | Optional | The type of the deposit transaction: ADJUSTMENT, ATMDEPOSIT, ATMWITHDRAWAL, BILLPAYMENT, CASHIERSCHECK, CHECK, DEPOSIT, DIRECTDEPOSIT, DIVIDEND, FEE, INTEREST, PERSONTOPERSON, POSCREDIT, POSDEBIT, PREAUTHORIZEDDEPOSIT, PREAUTHORIZEDWITHDRAWAL, TRANSFER, WITHDRAWAL. Canadian accounts will also use these for chequing account transactions to ensure interoperability |
| `payee` | `String` | Optional | Payee name. This is deprecated and will be removed in a future major release in place of `transactionPayee` which provides detailed information of a payee's name and place of business on the `Transaction` entity<br><br>**Constraints**: *Maximum Length*: `255` |
| `check_number` | `Integer` | Optional | Check number, or cheque number on Canadian accounts |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
deposit_transaction_entity = DepositTransactionEntity.new(
  transaction_type: DepositTransactionType3::INTEREST,
  payee: 'payee4',
  check_number: 230,
  account_id: 'accountId4',
  transaction_id: 'transactionId4',
  posted_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  transaction_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  description: 'description6',
  account_category: 'Deposit Transaction entity',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

