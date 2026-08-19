
# Deposit Transaction Type 3

The type of the deposit transaction: ADJUSTMENT, ATMDEPOSIT, ATMWITHDRAWAL, BILLPAYMENT, CASHIERSCHECK, CHECK, DEPOSIT, DIRECTDEPOSIT, DIVIDEND, FEE, INTEREST, PERSONTOPERSON, POSCREDIT, POSDEBIT, PREAUTHORIZEDDEPOSIT, PREAUTHORIZEDWITHDRAWAL, TRANSFER, WITHDRAWAL. Canadian accounts will also use these for chequing account transactions to ensure interoperability

*This model accepts additional fields of type Object.*

## Enumeration

`DepositTransactionType3`

## Fields

| Name |
|  --- |
| `ADJUSTMENT` |
| `ATMDEPOSIT` |
| `ATMWITHDRAWAL` |
| `BILLPAYMENT` |
| `CASHIERSCHECK` |
| `CHECK` |
| `DEPOSIT` |
| `DIRECTDEPOSIT` |
| `DIVIDEND` |
| `FEE` |
| `INTEREST` |
| `PERSONTOPERSON` |
| `POSCREDIT` |
| `POSDEBIT` |
| `PREAUTHORIZEDDEPOSIT` |
| `PREAUTHORIZEDWITHDRAWAL` |
| `TRANSFER` |
| `WITHDRAWAL` |

## Example

```ruby
deposit_transaction_type3 = DepositTransactionType3::PREAUTHORIZEDDEPOSIT
```

