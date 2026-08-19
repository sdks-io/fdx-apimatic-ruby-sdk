
# Customer to Account Relationship Entity

Describes an account related to a customer

*This model accepts additional fields of type Object.*

## Structure

`CustomerToAccountRelationshipEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | Account ID of the related account<br><br>**Constraints**: *Maximum Length*: `256` |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | Links to the account, or to invoke other APIs |
| `relationship` | [`AccountHolderRelationship3`](../../doc/models/account-holder-relationship-3.md) | Optional | Type of relationship to the account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
customer_to_account_relationship_entity = CustomerToAccountRelationshipEntity.new(
  account_id: 'accountId2',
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
  relationship: AccountHolderRelationship3::FOR_BENEFIT_OF_SECONDARY,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

