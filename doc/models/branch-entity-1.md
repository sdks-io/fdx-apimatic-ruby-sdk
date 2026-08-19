
# Branch Entity 1

Branch details associated with this account

*This model accepts additional fields of type Object.*

## Structure

`BranchEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `branch_id` | `String` | Optional | Branch number |
| `name` | `String` | Optional | Name of the branch |
| `locations` | [`Array[PaymentDeliveryAddressEntity]`](../../doc/models/payment-delivery-address-entity.md) | Optional | Location of the branch |
| `financial_institution` | [`FinancialInstitutionEntity2`](../../doc/models/financial-institution-entity-2.md) | Optional | Financial institution associated with the branch |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
branch_entity1 = BranchEntity1.new(
  branch_id: 'branchId8',
  name: 'name6',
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
    )
  ],
  financial_institution: FinancialInstitutionEntity2.new(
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
      )
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

