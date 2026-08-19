
# Digital Wallet Transaction Entity

A transaction on a digital wallet account

*This model accepts additional fields of type Object.*

## Structure

`DigitalWalletTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction_type` | [`DigitalWalletTransactionType2`](../../doc/models/digital-wallet-transaction-type-2.md) | Optional | ADJUSTMENT, BILL_PAYMENT, CREDIT, DEBIT, DEPOSIT, DIRECT_DEPOSIT, DIVIDEND, FEE, INTEREST, MERCHANT_PAYMENT, MERCHANT_REFUND, TRANSFER_IN, TRANSFER_OUT, WITHDRAWAL |
| `payee` | `String` | Optional | Payee name. This is deprecated and will be removed in a future major release in place of `transactionPayee` which provides detailed information of a payee's name and place of business on the `Transaction` entity<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
digital_wallet_transaction_entity = DigitalWalletTransactionEntity.new(
  transaction_type: DigitalWalletTransactionType2::TRANSFER_OUT,
  payee: 'payee2',
  account_id: 'accountId4',
  transaction_id: 'transactionId4',
  posted_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  transaction_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  description: 'description6',
  account_category: 'Digital Wallet Transaction entity',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

