
# Statement Encoded Entity 1

A JSON response with Base64-encoded statement image as StatementEncoded entity if not encrypted, or as the JSON payload which is encrypted for an application/jwt response

*This model accepts additional fields of type Object.*

## Structure

`StatementEncodedEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | Corresponds to accountId in Account entity<br><br>**Constraints**: *Maximum Length*: `256` |
| `statement_id` | `String` | Optional | Long-term persistent identity of the statement<br><br>**Constraints**: *Maximum Length*: `256` |
| `statement_date` | `Date` | Optional | Date of the statement |
| `description` | `String` | Optional | Description of statement |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | The links to retrieve this account statement, or to invoke other APIs |
| `status` | [`DocumentStatus2`](../../doc/models/document-status-2.md) | Optional | Availability status of statement |
| `image_type` | [`ContentTypes1`](../../doc/models/content-types-1.md) | Optional | File type of the Base64-encoded image, one of the image types application/pdf, application/zip, image/gif, image/jpeg, image/png, image/tiff |
| `image` | `Binary` | Optional | Base64-encoded image of the account statement, in the given image type. A file of the given imageType can also be delivered separately via a link included in the inherited `links` field if the file is too large to deliver here via base64 encoding |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
statement_encoded_entity1 = StatementEncodedEntity1.new(
  account_id: 'accountId6',
  statement_id: 'statementId0',
  statement_date: Date.iso8601('2021-07-15'),
  description: 'description6',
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

