
# Statement Entity

An account statement

*This model accepts additional fields of type Object.*

## Structure

`StatementEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | Corresponds to accountId in Account entity<br><br>**Constraints**: *Maximum Length*: `256` |
| `statement_id` | `String` | Optional | Long-term persistent identity of the statement<br><br>**Constraints**: *Maximum Length*: `256` |
| `statement_date` | `Date` | Optional | Date of the statement |
| `description` | `String` | Optional | Description of statement |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | The links to retrieve this account statement, or to invoke other APIs |
| `status` | [`DocumentStatus2`](../../doc/models/document-status-2.md) | Optional | Availability status of statement |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
statement_entity = StatementEntity.new(
  account_id: 'accountId2',
  statement_id: 'statementId4',
  statement_date: Date.iso8601('2021-07-15'),
  description: 'description2',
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
```

