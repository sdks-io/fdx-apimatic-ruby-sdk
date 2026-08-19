
# Payment Network Identifier Type

Enumerated values for type of account `identifier` used on a payment network.

| Value | Description |
|-------|-------------|
| ACCOUNT_NUMBER | The 'real' account number, which is sensitive data and should only be exchanged if encrypted |
| IBAN | International Bank Account Number used with BIC (aka SWIFT code), also sensitive data and should only be exchanged if encrypted |
| TOKENIZED_ACCOUNT_NUMBER | A token representation of an account number which Provider or Token Issuer can use to identify the real account |

*This model accepts additional fields of type Object.*

## Enumeration

`PaymentNetworkIdentifierType`

## Fields

| Name |
|  --- |
| `ACCOUNT_NUMBER` |
| `IBAN` |
| `TOKENIZED_ACCOUNT_NUMBER` |

## Example

```ruby
payment_network_identifier_type = PaymentNetworkIdentifierType::ACCOUNT_NUMBER
```

