
# Payment Initiation Party to Payment Method Entity

Registration between a payment initiation party and a Payment Method

*This model accepts additional fields of type Object.*

## Structure

`PaymentInitiationPartyToPaymentMethodEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `registration_id` | `String` | Optional | Registration ID<br><br>**Constraints**: *Maximum Length*: `256` |
| `payment_method` | [`PaymentMethodEntity2`](../../doc/models/payment-method-entity-2.md) | Optional | Payment method details |
| `account` | [Payment Method Credit Account entity](../../doc/models/payment-method-credit-account-entity.md) \| [Payment Method Debit Account entity](../../doc/models/payment-method-debit-account-entity.md) \| nil | Optional | This is a container for one-of cases. |
| `locations` | [`Array[PaymentDeliveryAddressEntity]`](../../doc/models/payment-delivery-address-entity.md) | Optional | Address associated with the payment method registration of a payment initiation party |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_initiation_party_to_payment_method_entity = PaymentInitiationPartyToPaymentMethodEntity.new(
  registration_id: 'registrationId2',
  payment_method: PaymentMethodEntity2.new(
    payment_method_id: 'paymentMethodId4',
    external_local_instrument1_code: 'externalLocalInstrument1Code0',
    external_clearing_system_identification1_code: 'externalClearingSystemIdentification1Code6',
    external_clearing_system_identification1_proprietary: 'externalClearingSystemIdentification1Proprietary0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  account: PaymentMethodCreditAccountEntity.new(
    account_registration_id: 'accountRegistrationId8',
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
  ),
  locations: [
    PaymentDeliveryAddressEntity.new(
      type: DeliveryAddressType2::HOME,
      address: ElectronicAddressEntity.new(
        email_address_text: 'emailAddressText4',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

