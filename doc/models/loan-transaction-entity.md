
# Loan Transaction Entity

A transaction on a loan account

*This model accepts additional fields of type Object.*

## Structure

`LoanTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction_type` | [`LoanTransactionType2`](../../doc/models/loan-transaction-type-2.md) | Optional | PAYMENT, FEE, ADJUSTMENT, INTEREST |
| `payment_details` | [`PaymentDetailsEntity1`](../../doc/models/payment-details-entity-1.md) | Optional | Breakdown of payment details |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
loan_transaction_entity = LoanTransactionEntity.new(
  transaction_type: LoanTransactionType2::PAYOFF,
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
  account_category: 'Loan Transaction entity',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

