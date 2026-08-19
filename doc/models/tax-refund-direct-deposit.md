
# Tax Refund Direct Deposit

IRS Form 8888 Direct Deposit Information

*This model accepts additional fields of type Object.*

## Structure

`TaxRefundDirectDeposit`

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
tax_refund_direct_deposit = TaxRefundDirectDeposit.new(
  institution_name: 'institutionName8',
  rtn: 'rtn2',
  account_number: 'accountNumber8',
  account_nick_name: 'accountNickName6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

