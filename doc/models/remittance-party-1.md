
# Remittance Party 1

Identification of the creditor party to the transaction for the funds received, can include `accountNumber` which is sensitive data and should be encrypted

*This model accepts additional fields of type Object.*

## Structure

`RemittanceParty1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Company or individual name of the remittance debtor or creditor |
| `account_number` | `String` | Optional | Full account number for the source or recipient account of the remittance debit or credit. If not masked this is sensitive data which should be encrypted in the response |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
remittance_party1 = RemittanceParty1.new(
  name: 'name4',
  account_number: 'accountNumber8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

