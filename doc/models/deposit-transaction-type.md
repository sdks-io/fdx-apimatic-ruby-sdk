
# Deposit Transaction Type

The type of a deposit transaction. Canadian accounts will also use CASHIERSCHECK and CHECK for chequing account transactions to ensure interoperability

*This model accepts additional fields of type Object.*

## Enumeration

`DepositTransactionType`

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
deposit_transaction_type = DepositTransactionType::POSCREDIT
```

