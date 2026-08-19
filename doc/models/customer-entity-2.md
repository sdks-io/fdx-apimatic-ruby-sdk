
# Customer Entity 2

Customer by ID as a JSON response if not encrypted, or as the JSON payload which is encrypted for an application/jwt response

*This model accepts additional fields of type Object.*

## Structure

`CustomerEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emails` | `Array[String]` | Optional | Array of the contact email addresses |
| `addresses` | [`Array[DeliveryAddress]`](../../doc/models/delivery-address.md) | Optional | Array of the contact physical addresses |
| `telephones` | [`Array[TelephoneNumberPlusExtension]`](../../doc/models/telephone-number-plus-extension.md) | Optional | Array of the contact telephone numbers, with extension if any |
| `date_of_birth` | `Date` | Optional | The person's date of birth |
| `tax_id` | `String` | Optional | Country specific Tax Id associated with this customer. Masked as last four, e.g. xxx-xx-0123, or passed in encrypted payload. (SIN or NAS in Canada, SSN or TIN in US, etc.) |
| `tax_id_country` | [`Iso3166CountryCode2`](../../doc/models/iso-3166-country-code-2.md) | Optional | Country originating the Customer's taxId element |
| `government_id` | `String` | Optional | A federal (such as passport) or state (such as driver's license) issued identifier |
| `customer_id` | `String` | Optional | Long-term persistent identity of the customer. This identity must be unique to the owning institution<br><br>**Constraints**: *Maximum Length*: `256` |
| `type` | [`BusinessOrConsumerType3`](../../doc/models/business-or-consumer-type-3.md) | Optional | Type of entity. One of BUSINESS or CONSUMER |
| `name` | [`CustomerNameEntity3`](../../doc/models/customer-name-entity-3.md) | Optional | The customer's name |
| `business_customer` | [`BusinessCustomerEntity2`](../../doc/models/business-customer-entity-2.md) | Optional | The business customer information, only used if 'type' is 'BUSINESS'. |
| `customer_start_date` | `Date` | Optional | The customer's start date at the financial institution |
| `last_activity_date` | `Date` | Optional | The customer's date of last account activity at the financial institution |
| `accounts` | [`Array[CustomerToAccountRelationshipEntity]`](../../doc/models/customer-to-account-relationship-entity.md) | Optional | List of accounts related to this customer |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
customer_entity2 = CustomerEntity2.new(
  emails: [
    'emails5',
    'emails6',
    'emails7'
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
  date_of_birth: Date.iso8601('2021-07-15'),
  tax_id: 'taxId8',
  customer_start_date: Date.iso8601('2021-07-15'),
  last_activity_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

