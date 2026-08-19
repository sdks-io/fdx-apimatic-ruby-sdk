
# Payment Method

Specifies the method of this payment. One of CASH, CHECK or DIRECT_DEPOSIT. To ensure interoperability CHECK also applies for payment to Canadian chequing accounts

*This model accepts additional fields of type Object.*

## Enumeration

`PaymentMethod`

## Fields

| Name |
|  --- |
| `CASH` |
| `CHECK` |
| `DIRECT_DEPOSIT` |

## Example

```ruby
payment_method = PaymentMethod::CASH
```

