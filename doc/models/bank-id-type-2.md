
# Bank Id Type 2

If not specified, bankId should be interpreted as ABA for US accounts and be omitted for Canadian accounts (which use bankInstitutionId and bankTransitId)

*This model accepts additional fields of type Object.*

## Enumeration

`BankIdType2`

## Fields

| Name |
|  --- |
| `BIC` |
| `CA_ROUTING_NUMBER` |
| `US_ABA_NUMBER` |

## Example

```ruby
bank_id_type2 = BankIdType2::BIC
```

