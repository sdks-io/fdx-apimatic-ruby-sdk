
# Customers Entity

List of customers

*This model accepts additional fields of type Object.*

## Structure

`CustomersEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata3`](../../doc/models/page-metadata-3.md) | Optional | Information required to paginate results |
| `links` | [`PageMetadataLinks3`](../../doc/models/page-metadata-links-3.md) | Optional | Links used to paginate results |
| `customers` | [`Array[CustomerEntity]`](../../doc/models/customer-entity.md) | Optional | Array of customers |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
customers_entity = CustomersEntity.new(
  page: PageMetadata3.new(
    next_offset: 'nextOffset4',
    next_page_key: 'nextPageKey8',
    prev_offset: 'prevOffset0',
    previous_page_key: 'previousPageKey6',
    total_elements: 88,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  links: PageMetadataLinks3.new(
    mnext: HateoasLink1.new(
      href: 'href4',
      action: HttpActionType2::DELETE,
      rel: 'rel8',
      types: [
        ContentTypes::ENUM_APPLICATIONZIP
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    prev: HateoasLink2.new(
      href: 'href8',
      action: HttpActionType2::GET,
      rel: 'rel2',
      types: [
        ContentTypes::ENUM_APPLICATIONZIP
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  customers: [
    CustomerEntity.new(
      emails: [
        'emails1',
        'emails2'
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
      tax_id: 'taxId8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    CustomerEntity.new(
      emails: [
        'emails1',
        'emails2'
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
      tax_id: 'taxId8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    CustomerEntity.new(
      emails: [
        'emails1',
        'emails2'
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
      tax_id: 'taxId8',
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

