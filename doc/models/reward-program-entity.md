
# Reward Program Entity

Reward program detail

*This model accepts additional fields of type Object.*

## Structure

`RewardProgramEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reward_program_id` | `String` | Optional | Long term persistent identity of the reward program<br><br>**Constraints**: *Maximum Length*: `256` |
| `program_name` | `String` | Optional | Name of reward program |
| `program_url` | `String` | Optional | URL of reward program |
| `memberships` | [`Array[RewardProgramMembershipEntity]`](../../doc/models/reward-program-membership-entity.md) | Optional | Array of reward memberships |
| `fi_attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
reward_program_entity = RewardProgramEntity.new(
  reward_program_id: 'rewardProgramId6',
  program_name: 'programName4',
  program_url: 'programUrl8',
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
```

