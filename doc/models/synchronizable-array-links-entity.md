
# Synchronizable Array Links Entity

Resource URLs for retrieving changes, next or previous datasets

*This model accepts additional fields of type Object.*

## Structure

`SynchronizableArrayLinksEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mnext` | [`HateoasLink1`](../../doc/models/hateoas-link-1.md) | Optional | Resource URL for retrieving next dataset |
| `prev` | [`HateoasLink2`](../../doc/models/hateoas-link-2.md) | Optional | Resource URL for retrieving previous dataset |
| `updates` | [`HateoasLink6`](../../doc/models/hateoas-link-6.md) | Optional | Resource URL for retrieving updates since last request |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
synchronizable_array_links_entity = SynchronizableArrayLinksEntity.new(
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
)
```

