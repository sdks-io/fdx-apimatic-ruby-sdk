
# Account Contact Entity 1

AccountContact entity as a JSON response if not encrypted, or as the JSON payload which is encrypted for an application/jwt response

*This model accepts additional fields of type Object.*

## Structure

`AccountContactEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emails` | `Array[String]` | Optional | Array of the contact email addresses |
| `addresses` | [`Array[DeliveryAddress]`](../../doc/models/delivery-address.md) | Optional | Array of the contact physical addresses |
| `telephones` | [`Array[TelephoneNumberPlusExtension]`](../../doc/models/telephone-number-plus-extension.md) | Optional | Array of the contact telephone numbers, with extension if any |
| `holders` | [`Array[AccountHolderEntity]`](../../doc/models/account-holder-entity.md) | Optional | Owners of the account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account_contact_entity1 = AccountContactEntity1.new(
  emails: [
    'emails7',
    'emails8',
    'emails9'
  ],
  addresses: [
    DeliveryAddress.new(
      line1: 'line16',
      line2: 'line28',
      line3: 'line36',
      city: 'city4',
      region: 'region0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    DeliveryAddress.new(
      line1: 'line16',
      line2: 'line28',
      line3: 'line36',
      city: 'city4',
      region: 'region0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    DeliveryAddress.new(
      line1: 'line16',
      line2: 'line28',
      line3: 'line36',
      city: 'city4',
      region: 'region0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  telephones: [
    TelephoneNumberPlusExtension.new(
      type: TelephoneNumberPurpose2::HOME,
      country: 'country0',
      number: 'number4',
      network: TelephoneNetwork::PAGER,
      primary: false,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    TelephoneNumberPlusExtension.new(
      type: TelephoneNumberPurpose2::HOME,
      country: 'country0',
      number: 'number4',
      network: TelephoneNetwork::PAGER,
      primary: false,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  holders: [
    AccountHolderEntity.new(
      emails: [
        'emails5',
        'emails6'
      ],
      addresses: [
        DeliveryAddress.new(
          line1: 'line16',
          line2: 'line28',
          line3: 'line36',
          city: 'city4',
          region: 'region0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        DeliveryAddress.new(
          line1: 'line16',
          line2: 'line28',
          line3: 'line36',
          city: 'city4',
          region: 'region0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      telephones: [
        TelephoneNumberPlusExtension.new(
          type: TelephoneNumberPurpose2::HOME,
          country: 'country0',
          number: 'number4',
          network: TelephoneNetwork::PAGER,
          primary: false,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      date_of_birth: Date.iso8601('2016-03-13'),
      tax_id: 'taxId2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    AccountHolderEntity.new(
      emails: [
        'emails5',
        'emails6'
      ],
      addresses: [
        DeliveryAddress.new(
          line1: 'line16',
          line2: 'line28',
          line3: 'line36',
          city: 'city4',
          region: 'region0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        DeliveryAddress.new(
          line1: 'line16',
          line2: 'line28',
          line3: 'line36',
          city: 'city4',
          region: 'region0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      telephones: [
        TelephoneNumberPlusExtension.new(
          type: TelephoneNumberPurpose2::HOME,
          country: 'country0',
          number: 'number4',
          network: TelephoneNetwork::PAGER,
          primary: false,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      date_of_birth: Date.iso8601('2016-03-13'),
      tax_id: 'taxId2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    AccountHolderEntity.new(
      emails: [
        'emails5',
        'emails6'
      ],
      addresses: [
        DeliveryAddress.new(
          line1: 'line16',
          line2: 'line28',
          line3: 'line36',
          city: 'city4',
          region: 'region0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        DeliveryAddress.new(
          line1: 'line16',
          line2: 'line28',
          line3: 'line36',
          city: 'city4',
          region: 'region0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      telephones: [
        TelephoneNumberPlusExtension.new(
          type: TelephoneNumberPurpose2::HOME,
          country: 'country0',
          number: 'number4',
          network: TelephoneNetwork::PAGER,
          primary: false,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      date_of_birth: Date.iso8601('2016-03-13'),
      tax_id: 'taxId2',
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

