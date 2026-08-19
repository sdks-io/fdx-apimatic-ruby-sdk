
# An Array of Statements

A paginated array of account statements

*This model accepts additional fields of type Object.*

## Structure

`AnArrayOfStatements`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Page keys for navigating result sets |
| `links` | [`PageMetadataLinks1`](../../doc/models/page-metadata-links-1.md) | Optional | Resource URLs for navigating result sets |
| `statements` | [`Array[StatementEntity]`](../../doc/models/statement-entity.md) | Optional | An array of Statement, each with its HATEOAS link to retrieve the account statement |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
an_array_of_statements = AnArrayOfStatements.new(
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
  statements: [
    StatementEntity.new(
      account_id: 'accountId8',
      statement_id: 'statementId8',
      statement_date: Date.iso8601('2016-03-13'),
      description: 'description8',
      links: [
        HateoasLink.new(
          href: 'href6',
          action: HttpActionType2::PATCH,
          rel: 'rel0',
          types: [
            ContentTypes::ENUM_APPLICATIONZIP,
            ContentTypes::ENUM_IMAGEGIF
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        HateoasLink.new(
          href: 'href6',
          action: HttpActionType2::PATCH,
          rel: 'rel0',
          types: [
            ContentTypes::ENUM_APPLICATIONZIP,
            ContentTypes::ENUM_IMAGEGIF
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    StatementEntity.new(
      account_id: 'accountId8',
      statement_id: 'statementId8',
      statement_date: Date.iso8601('2016-03-13'),
      description: 'description8',
      links: [
        HateoasLink.new(
          href: 'href6',
          action: HttpActionType2::PATCH,
          rel: 'rel0',
          types: [
            ContentTypes::ENUM_APPLICATIONZIP,
            ContentTypes::ENUM_IMAGEGIF
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        HateoasLink.new(
          href: 'href6',
          action: HttpActionType2::PATCH,
          rel: 'rel0',
          types: [
            ContentTypes::ENUM_APPLICATIONZIP,
            ContentTypes::ENUM_IMAGEGIF
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    StatementEntity.new(
      account_id: 'accountId8',
      statement_id: 'statementId8',
      statement_date: Date.iso8601('2016-03-13'),
      description: 'description8',
      links: [
        HateoasLink.new(
          href: 'href6',
          action: HttpActionType2::PATCH,
          rel: 'rel0',
          types: [
            ContentTypes::ENUM_APPLICATIONZIP,
            ContentTypes::ENUM_IMAGEGIF
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        HateoasLink.new(
          href: 'href6',
          action: HttpActionType2::PATCH,
          rel: 'rel0',
          types: [
            ContentTypes::ENUM_APPLICATIONZIP,
            ContentTypes::ENUM_IMAGEGIF
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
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

