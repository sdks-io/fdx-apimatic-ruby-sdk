
# Data Provider Records at Ecosystem Registry

Data provider records at Ecosystem Registry. Properties in this structure use 'snake_case' names to match the properties in [IETF RFC 7591](https://datatracker.ietf.org/doc/rfc7591/).

*This model accepts additional fields of type Object.*

## Structure

`DataProviderRecordsAtEcosystemRegistry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Page keys for navigating result sets |
| `links` | [`PageMetadataLinks1`](../../doc/models/page-metadata-links-1.md) | Optional | Resource URLs for navigating result sets |
| `data_providers` | [`Array[DataProviderAtEcosystemRegistry]`](../../doc/models/data-provider-at-ecosystem-registry.md) | Required | Data providers retrieved by the operation |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
data_provider_records_at_ecosystem_registry = DataProviderRecordsAtEcosystemRegistry.new(
  data_providers: [
    DataProviderAtEcosystemRegistry.new(
      name: 'name0',
      description: 'description0',
      uri: 'uri4',
      logo_uri: 'logo_uri6',
      contacts: [
        'contacts7'
      ],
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
  links: PageMetadataLinks1.new(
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
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

