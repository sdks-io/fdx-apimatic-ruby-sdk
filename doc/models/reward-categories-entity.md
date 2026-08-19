
# Reward Categories Entity

An optionally paginated array of reward categories

*This model accepts additional fields of type Object.*

## Structure

`RewardCategoriesEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Page keys for navigating result sets |
| `links` | [`PageMetadataLinks1`](../../doc/models/page-metadata-links-1.md) | Optional | Resource URLs for navigating result sets |
| `reward_categories` | [`Array[RewardCategoryEntity]`](../../doc/models/reward-category-entity.md) | Optional | Array of reward categories<br><br>**Constraints**: *Unique Items Required* |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
reward_categories_entity = RewardCategoriesEntity.new(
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
  reward_categories: [
    RewardCategoryEntity.new(
      reward_program_id: 'rewardProgramId4',
      category_name: 'categoryName8',
      category_id: 'categoryId0',
      multiplier: 249.64,
      description: 'description0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    RewardCategoryEntity.new(
      reward_program_id: 'rewardProgramId4',
      category_name: 'categoryName8',
      category_id: 'categoryId0',
      multiplier: 249.64,
      description: 'description0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    RewardCategoryEntity.new(
      reward_program_id: 'rewardProgramId4',
      category_name: 'categoryName8',
      category_id: 'categoryId0',
      multiplier: 249.64,
      description: 'description0',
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

