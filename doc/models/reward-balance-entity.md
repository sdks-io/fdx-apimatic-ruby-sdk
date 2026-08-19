
# Reward Balance Entity

Reward program balance

*This model accepts additional fields of type Object.*

## Structure

`RewardBalanceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name used to denominate the balance |
| `type` | [`RewardType1`](../../doc/models/reward-type-1.md) | Optional | The type of the reward balance - CASHBACK, MILES, POINTS |
| `balance` | `Float` | Optional | Total units available for redemption at time of download |
| `accrued_ytd` | `Float` | Optional | Total units accrued in the current program year at time of download<br><br>**Constraints**: `>= 0` |
| `redeemed_ytd` | `Float` | Optional | Total units redeemed in the current program year at time of download<br><br>**Constraints**: `>= 0` |
| `qualifying` | `TrueClass \| FalseClass` | Optional | Balance used for qualifying purposes<br><br>**Default**: `false` |
| `fi_attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
reward_balance_entity = RewardBalanceEntity.new(
  name: 'name2',
  type: RewardType1::POINTS,
  balance: 50.86,
  accrued_ytd: 16.82,
  redeemed_ytd: 165.02,
  qualifying: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

