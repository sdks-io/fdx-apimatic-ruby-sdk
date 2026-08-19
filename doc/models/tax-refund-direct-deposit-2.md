
# Tax Refund Direct Deposit 2

Tax refund direct deposit information

*This model accepts additional fields of type Object.*

## Structure

`TaxRefundDirectDeposit2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `institution_name` | `String` | Optional | Name of institution |
| `rtn` | `String` | Optional | Routing transit number |
| `account_number` | `String` | Optional | Account number |
| `account_nick_name` | `String` | Optional | Account nickname |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tax_refund_direct_deposit2 = TaxRefundDirectDeposit2.new(
  institution_name: 'institutionName6',
  rtn: 'rtn0',
  account_number: 'accountNumber4',
  account_nick_name: 'accountNickName4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

