
# Funding Source

Accounts for customer's alternate funding sources from which FI can transfer funds to cover transactions if customer has overdraft protection from a consented account. In the order of which accounts will be attempted to transfer the coverage amount needed. Contains masked or truncated account number or nickname, account type and/or institution name for full clarity on an internal or external funding source

*This model accepts additional fields of type Object.*

## Structure

`FundingSource`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | Long-term persistent identity of the funding source account, not an account number. This identity must be unique to the owning institution<br><br>**Constraints**: *Maximum Length*: `256` |
| `account_number_display` | `String` | Optional | Funding source account's masked or truncated account number or its nickname for display to the customer |
| `account_type` | [`AccountType1`](../../doc/models/account-type-1.md) | Optional | Type of the funding source account |
| `institution_name` | `String` | Optional | The name of the institution holding the account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
funding_source = FundingSource.new(
  account_id: 'accountId6',
  account_number_display: 'accountNumberDisplay2',
  account_type: AccountType1::INVESTMENTACCOUNT,
  institution_name: 'institutionName4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

