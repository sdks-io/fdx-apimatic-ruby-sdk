
# Reward Programs Entity

An optionally paginated array of reward programs

*This model accepts additional fields of type Object.*

## Structure

`RewardProgramsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Page keys for navigating result sets |
| `links` | [`PageMetadataLinks1`](../../doc/models/page-metadata-links-1.md) | Optional | Resource URLs for navigating result sets |
| `reward_programs` | [`Array[RewardProgramEntity]`](../../doc/models/reward-program-entity.md) | Optional | Array of reward programs |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
reward_programs_entity = RewardProgramsEntity.new(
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
  reward_programs: [
    RewardProgramEntity.new(
      reward_program_id: 'rewardProgramId8',
      program_name: 'programName0',
      program_url: 'programUrl2',
      memberships: [
        RewardProgramMembershipEntity.new(
          account_ids: [
            'accountIds7',
            'accountIds8'
          ],
          account_id: 'accountId2',
          customer_id: 'customerId6',
          member_id: 'memberId2',
          member_number: 'memberNumber6',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        RewardProgramMembershipEntity.new(
          account_ids: [
            'accountIds7',
            'accountIds8'
          ],
          account_id: 'accountId2',
          customer_id: 'customerId6',
          member_id: 'memberId2',
          member_number: 'memberNumber6',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      fi_attributes: [
        FiAttributeEntity.new(
          name: 'name6',
          value: 'value8',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        FiAttributeEntity.new(
          name: 'name6',
          value: 'value8',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        FiAttributeEntity.new(
          name: 'name6',
          value: 'value8',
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

