
# Bank Id Type

Enumerated values for type of `bankId`, or routing number. `bankId` and `bankIdType` can both be omitted if not needed, such as for IBAN transfers or Canadian institutions

| Value | Description |
|-------|-------------|
| BIC | Bank Identifier Code, also known as SWIFT code. Typically 8 or 11 characters long and includes information like the bank, country, and location |
| CA_ROUTING_NUMBER | The Canadian 3-digit Institution ID (FID) and 5-digit Transit numbers in bankInstitutionId and bankTransitId, including leading zeroes |
| US_ABA_NUMBER | The typically 9-digit routing transit number (RTN) associated with the account number at a US institution |

*This model accepts additional fields of type Object.*

## Enumeration

`BankIdType`

## Fields

| Name |
|  --- |
| `BIC` |
| `CA_ROUTING_NUMBER` |
| `US_ABA_NUMBER` |

## Example

```ruby
bank_id_type = BankIdType::US_ABA_NUMBER
```

