
# State and Local Tax Withholding 2

State and Local tax withholding, from IRS's IRIS schema

*This model accepts additional fields of type Object.*

## Structure

`StateAndLocalTaxWithholding2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `state_code` | [`StateCode1`](../../doc/models/state-code-1.md) | Optional | State two-digit code |
| `state` | [`StateTaxWithholding2`](../../doc/models/state-tax-withholding-2.md) | Optional | Amount of state income tax withheld |
| `local` | [`LocalTaxWithholding2`](../../doc/models/local-tax-withholding-2.md) | Optional | Amount of local income tax withheld, if any |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
state_and_local_tax_withholding2 = StateAndLocalTaxWithholding2.new(
  state_code: StateCode1::PW,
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

