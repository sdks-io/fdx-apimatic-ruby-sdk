
# Payment Method Credit Account Entity

A payment initiation party's payment method that credits an account

*This model accepts additional fields of type Object.*

## Structure

`PaymentMethodCreditAccountEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_registration_id` | `String` | Optional | Unique identifier of the registration of the destination account to the<br>payment method associated with a particular payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `direct_deposit` | [`DirectDepositEntity`](../../doc/models/direct-deposit-entity.md) | Optional | Direct deposit details |
| `destination_account` | [`PaymentGenericAccountEntity1`](../../doc/models/payment-generic-account-entity-1.md) | Optional | Destination account details |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_method_credit_account_entity = PaymentMethodCreditAccountEntity.new(
  account_registration_id: 'accountRegistrationId0',
  direct_deposit: DirectDepositEntity.new(
    direct_deposit_id: 'directDepositId8',
    registration_type_code: 'registrationTypeCode6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  destination_account: PaymentGenericAccountEntity1.new(
    account_number: 'accountNumber0',
    account_type: AccountType3::SARSEP,
    name: 'name2',
    currency_code: Iso4217CurrencyCode5::MRU,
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

