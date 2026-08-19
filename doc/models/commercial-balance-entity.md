
# Commercial Balance Entity

A specific treasury management defined balance

*This model accepts additional fields of type Object.*

## Structure

`CommercialBalanceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `commercial_code` | [`CommercialCodeEntity1`](../../doc/models/commercial-code-entity-1.md) | Optional | The code for a specific treasury management defined field |
| `amount` | `Float` | Optional | The treasury management balance amount |
| `memo` | `String` | Optional | Memo field for the treasury management balance amount |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
commercial_balance_entity = CommercialBalanceEntity.new(
  commercial_code: CommercialCodeEntity1.new(
    type: TreasuryManagementType::ISO,
    code: 'code6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  amount: 68.02,
  memo: 'memo4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

