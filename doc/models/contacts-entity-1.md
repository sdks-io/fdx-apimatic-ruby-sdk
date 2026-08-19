
# Contacts Entity 1

Employer's various contact information

*This model accepts additional fields of type Object.*

## Structure

`ContactsEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emails` | `Array[String]` | Optional | Array of the contact email addresses |
| `addresses` | [`Array[DeliveryAddress]`](../../doc/models/delivery-address.md) | Optional | Array of the contact physical addresses |
| `telephones` | [`Array[TelephoneNumberPlusExtension]`](../../doc/models/telephone-number-plus-extension.md) | Optional | Array of the contact telephone numbers, with extension if any |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
contacts_entity1 = ContactsEntity1.new(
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
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

