
# Direct Deposit 2

If payment by DIRECT_DEPOSIT, the details of the deposit account

*This model accepts additional fields of type Object.*

## Structure

`DirectDeposit2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `routing_transit_number` | `String` | Optional | The deposit bank's routing transit number |
| `account_number` | `String` | Optional | Account number last four for the deposit, i.e. masked xxxxx-x0000 |
| `account_type` | [`AccountType4`](../../doc/models/account-type-4.md) | Optional | Type of bank account into which deposit was made, typically CHECKING or SAVINGS. Canadian accounts will also use CHECKING for chequing account types to ensure interoperability |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
direct_deposit2 = DirectDeposit2.new(
  routing_transit_number: 'routingTransitNumber8',
  account_number: 'accountNumber4',
  account_type: AccountType4::ENUM_403B,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

