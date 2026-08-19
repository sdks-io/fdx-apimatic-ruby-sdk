
# State Exempt Income

State exempt income details

*This model accepts additional fields of type Object.*

## Structure

`StateExemptIncome`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `state_code` | [`StateCode1`](../../doc/models/state-code-1.md) | Optional | State two-digit code |
| `percent` | `Float` | Optional | This state's percent of total of enclosing fund |
| `amount` | `Float` | Optional | This state's exempt amount. Total of enclosing fund times state's percent |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
state_exempt_income = StateExemptIncome.new(
  state_code: StateCode1::IL,
  percent: 238.22,
  amount: 31.9,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

