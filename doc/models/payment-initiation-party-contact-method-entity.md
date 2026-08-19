
# Payment Initiation Party Contact Method Entity

A contact method for a payment initiation party.

*This model accepts additional fields of type Object.*

## Structure

`PaymentInitiationPartyContactMethodEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`ContactPreferencesType2`](../../doc/models/contact-preferences-type-2.md) | Optional | Type of the contact preference |
| `address` | [Electronic Address entity](../../doc/models/electronic-address-entity.md) \| [Telephone Number](../../doc/models/telephone-number.md) \| [Address](../../doc/models/address.md) \| nil | Optional | This is a container for one-of cases. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_initiation_party_contact_method_entity = PaymentInitiationPartyContactMethodEntity.new(
  type: ContactPreferencesType2::PHONE,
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
```

