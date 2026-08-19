
# Sweep Security Entity

A sweep security

*This model accepts additional fields of type Object.*

## Structure

`SweepSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `current_balance` | `Float` | Optional | Balance of funds in account |
| `available_balance` | `Float` | Optional | Balance of funds available for use |
| `balance_as_of` | `DateTime` | Optional | As-of date of balances |
| `checks` | `TrueClass \| FalseClass` | Optional | Whether or not checks can be written on the account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
sweep_security_entity = SweepSecurityEntity.new(
  current_balance: 154.9,
  available_balance: 135.48,
  balance_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  checks: false,
  security_category: 'Sweep Security entity',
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
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

