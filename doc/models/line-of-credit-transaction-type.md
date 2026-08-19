
# Line of Credit Transaction Type

Defines the type of a line of credit transaction:

* `ADJUSTMENT`: An adjustment or correction on the account
* `CHECK`: A convenience check transaction, or convenience cheque in Canada
* `FEE`: Fee charge. For example, a late payment fee
* `INTEREST`: Interest charge
* `PAYMENT`: A payment on the account
* `PURCHASE`: A purchase transaction
* `WITHDRAWAL`: A cash withdrawal transaction

*This model accepts additional fields of type Object.*

## Enumeration

`LineOfCreditTransactionType`

## Fields

| Name |
|  --- |
| `ADJUSTMENT` |
| `CHECK` |
| `FEE` |
| `INTEREST` |
| `PAYMENT` |
| `PURCHASE` |
| `WITHDRAWAL` |

## Example

```ruby
line_of_credit_transaction_type = LineOfCreditTransactionType::FEE
```

