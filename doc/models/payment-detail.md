
# Payment Detail

Detail for split payments

*This model accepts additional fields of type Object.*

## Structure

`PaymentDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PaymentMethod2`](../../doc/models/payment-method-2.md) | Optional | Name of the payment method, either CHECK or DIRECT_DEPOSIT (or CASH). To ensure interoperability CHECK also applies for payment to Canadian chequing accounts |
| `payment` | [`MonetaryAmount7`](../../doc/models/monetary-amount-7.md) | Optional | Amount of the check/cheque or direct deposit amount |
| `percent_split` | `Float` | Optional | Percentage split for this check/cheque or direct deposit |
| `check_number` | `String` | Optional | If payment method CHECK, the last four of the check/cheque number, i.e. xxxxx-x0000 |
| `direct_deposit` | [`DirectDeposit2`](../../doc/models/direct-deposit-2.md) | Optional | If payment by DIRECT_DEPOSIT, the details of the deposit account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_detail = PaymentDetail.new(
  method: PaymentMethod2::CASH,
  payment: MonetaryAmount7.new(
    amount: 255.38,
    currency: Iso4217CurrencyCode7::BOB,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  percent_split: 183.66,
  check_number: 'checkNumber8',
  direct_deposit: DirectDeposit2.new(
    routing_transit_number: 'routingTransitNumber4',
    account_number: 'accountNumber8',
    account_type: AccountType4::REGISTEREDEDUCATIONSAVINGSPLAN,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

