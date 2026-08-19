
# Payees Entity

A list of payees

*This model accepts additional fields of type Object.*

## Structure

`PayeesEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Page keys for navigating result sets |
| `updates` | [`UpdatesMetadataEntity2`](../../doc/models/updates-metadata-entity-2.md) | Optional | Update IDs for retrieving updates since query |
| `links` | [`SynchronizableArrayLinksEntity2`](../../doc/models/synchronizable-array-links-entity-2.md) | Optional | Resource URLs for navigating result sets |
| `payees` | [`Array[PayeeEntity]`](../../doc/models/payee-entity.md) | Required | Payees retrieved by the operation |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payees_entity = PayeesEntity.new(
  payees: [
    PayeeEntity.new(
      merchant: MerchantEntity1.new(
        status: PartyStatus3::ACTIVE,
        display_name: 'displayName2',
        name: CustomerNameEntity2.new(
          first: 'first6',
          middle: 'middle6',
          last: 'last0',
          suffix: 'suffix0',
          prefix: 'prefix8',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        address: DeliveryAddress2.new(
          line1: 'line18',
          line2: 'line20',
          line3: 'line38',
          city: 'city6',
          region: 'region2',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        phone: TelephoneNumber2.new(
          type: TelephoneNumberPurpose2::BOTH,
          country: 'country4',
          number: 'number8',
          network: TelephoneNetwork::LANDLINE,
          primary: false,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        merchant_account_ids: [
          'merchantAccountIds6'
        ],
        expires_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  page: PageMetadata.new(
    next_offset: 'nextOffset4',
    next_page_key: 'nextPageKey8',
    prev_offset: 'prevOffset0',
    previous_page_key: 'previousPageKey6',
    total_elements: 88,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  updates: UpdatesMetadataEntity2.new(
    next_update_id: 'nextUpdateId4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  links: SynchronizableArrayLinksEntity2.new(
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
    updates: HateoasLink6.new(
      href: 'href2',
      action: HttpActionType2::PATCH,
      rel: 'rel6',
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
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

