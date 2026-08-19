
# Transaction Reward Entity

Rewards earned on a transaction

*This model accepts additional fields of type Object.*

## Structure

`TransactionRewardEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `category_id` | `String` | Optional | Long term persistent identity of the reward category. This ID is mapped to a category definition returned by calling the getRewardProgramCategories operation<br><br>**Constraints**: *Maximum Length*: `256` |
| `accrued` | `Float` | Optional | Reward units accrued on this transaction |
| `adjusted` | `Float` | Optional | Reward units adjusted on this transaction |
| `type` | [`RewardType1`](../../doc/models/reward-type-1.md) | Optional | The type of the reward balance - CASHBACK, MILES, POINTS |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transaction_reward_entity = TransactionRewardEntity.new(
  category_id: 'categoryId2',
  accrued: 69.5,
  adjusted: 64.92,
  type: RewardType1::MILES,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

