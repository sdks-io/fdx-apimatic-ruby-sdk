
# Tax Exempt Income State Allocation

Tax exempt income by fund

*This model accepts additional fields of type Object.*

## Structure

`TaxExemptIncomeStateAllocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fund_name` | `String` | Optional | Name of fund |
| `exempt_amount` | `Float` | Optional | This fund's total amount of exempt interest dividends |
| `state_exempt_incomes` | [`Array[StateExemptIncome]`](../../doc/models/state-exempt-income.md) | Optional | Tax exempt income information by state |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tax_exempt_income_state_allocation = TaxExemptIncomeStateAllocation.new(
  fund_name: 'fundName4',
  exempt_amount: 118.06,
  state_exempt_incomes: [
    StateExemptIncome.new(
      state_code: StateCode1::OK,
      percent: 213.72,
      amount: 7.4,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    StateExemptIncome.new(
      state_code: StateCode1::OK,
      percent: 213.72,
      amount: 7.4,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    StateExemptIncome.new(
      state_code: StateCode1::OK,
      percent: 213.72,
      amount: 7.4,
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

