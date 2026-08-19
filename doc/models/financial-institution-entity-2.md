
# Financial Institution Entity 2

Financial institution associated with the branch

*This model accepts additional fields of type Object.*

## Structure

`FinancialInstitutionEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of the financial institution |
| `fi_id` | [ISO 9362:2014 Business Identifier Code entity](../../doc/models/iso-93622014-business-identifier-code-entity.md) \| [ISO 9362:2022 Business Identifier Code entity](../../doc/models/iso-93622022-business-identifier-code-entity.md) \| [Generic Financial Institution Id entity](../../doc/models/generic-financial-institution-id-entity.md) \| nil | Optional | This is a container for one-of cases. |
| `locations` | [`Array[PaymentDeliveryAddressEntity]`](../../doc/models/payment-delivery-address-entity.md) | Optional | Location of the financial institution |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
financial_institution_entity2 = FinancialInstitutionEntity2.new(
  name: 'name0',
  fi_id: Iso93622014BusinessIdentifierCodeEntity.new(
    bic_fi_dec2014_id: 'bicFIDec2014Id2',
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
    ),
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
    ),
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

