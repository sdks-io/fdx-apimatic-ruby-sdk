
# Line of Credit Transaction Entity

A line of credit transaction

*This model accepts additional fields of type Object.*

## Structure

`LineOfCreditTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction_type` | [`LineOfCreditTransactionType2`](../../doc/models/line-of-credit-transaction-type-2.md) | Optional | The type of the transaction on the line of credit account. `ADJUSTMENT`, `CHECK`, `FEE`, `INTEREST`, `PAYMENT`, `PURCHASE`, `WITHDRAWAL` |
| `check_number` | `Integer` | Optional | Check number, or cheque number on Canadian accounts |
| `payment_details` | [`PaymentDetailsEntity1`](../../doc/models/payment-details-entity-1.md) | Optional | Breakdown of payment details |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
line_of_credit_transaction_entity = LineOfCreditTransactionEntity.new(
  transaction_type: LineOfCreditTransactionType2::WITHDRAWAL,
  check_number: 172,
  payment_details: PaymentDetailsEntity1.new(
    principal_amount: 147.58,
    interest_amount: 32.1,
    insurance_amount: 96.02,
    escrow_amount: 117.32,
    pmi_amount: 250.6,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  account_id: 'accountId4',
  transaction_id: 'transactionId4',
  posted_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  transaction_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  description: 'description6',
  account_category: 'Line of Credit Transaction entity',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

