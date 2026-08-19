
# State and Local Tax Withholding

Income in a state and/or locality and its or their tax withholding

*This model accepts additional fields of type Object.*

## Structure

`StateAndLocalTaxWithholding`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `state_code` | [`StateCode1`](../../doc/models/state-code-1.md) | Optional | State two-digit code |
| `state` | [`StateTaxWithholding2`](../../doc/models/state-tax-withholding-2.md) | Optional | Amount of state income tax withheld |
| `local` | [`LocalTaxWithholding2`](../../doc/models/local-tax-withholding-2.md) | Optional | Amount of local income tax withheld, if any |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
state_and_local_tax_withholding = StateAndLocalTaxWithholding.new(
  state_code: StateCode1::FM,
  state: StateTaxWithholding2.new(
    tax_withheld: 128.78,
    tax_id: 'taxId0',
    income: 191.56,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  local: LocalTaxWithholding2.new(
    tax_withheld: 75.84,
    locality_name: 'localityName6',
    income: 244.5,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

