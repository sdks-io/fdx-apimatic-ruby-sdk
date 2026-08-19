
# Page Metadata Links 4

Resource URLs for navigating result sets. Pagination for `/accounts/{accountId}/payment-network` is deprecated in v6.5

*This model accepts additional fields of type Object.*

## Structure

`PageMetadataLinks4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mnext` | [`HateoasLink1`](../../doc/models/hateoas-link-1.md) | Optional | Resource URL for retrieving next dataset |
| `prev` | [`HateoasLink2`](../../doc/models/hateoas-link-2.md) | Optional | Resource URL for retrieving previous dataset |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
page_metadata_links4 = PageMetadataLinks4.new(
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
)
```

