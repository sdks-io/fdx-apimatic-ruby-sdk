
# Payment Method Debit Account Entity

A payment initiation party's payment method that debits an account

*This model accepts additional fields of type Object.*

## Structure

`PaymentMethodDebitAccountEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_registration_id` | `String` | Optional | Unique identifier of the registration of the sending account to the<br>payment method associated with a particular payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `sending_account` | [`PaymentGenericAccountEntity2`](../../doc/models/payment-generic-account-entity-2.md) | Optional | Sending account details |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_method_debit_account_entity = PaymentMethodDebitAccountEntity.new(
  account_registration_id: 'accountRegistrationId0',
  sending_account: PaymentGenericAccountEntity2.new(
    account_number: 'accountNumber0',
    account_type: AccountType3::NONQUALIFIEDPLAN,
    name: 'name2',
    currency_code: Iso4217CurrencyCode5::XBC,
    id: Iban2007IdentifierEntity.new(
      iban2007_id: 'iban2007Id4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

