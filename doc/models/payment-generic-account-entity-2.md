
# Payment Generic Account Entity 2

Sending account details

*This model accepts additional fields of type Object.*

## Structure

`PaymentGenericAccountEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_number` | `String` | Optional | Unique identifier of the account number<br><br>**Constraints**: *Maximum Length*: `256` |
| `account_type` | [`AccountType3`](../../doc/models/account-type-3.md) | Optional | Account type |
| `name` | `String` | Optional | Account name |
| `currency_code` | [`Iso4217CurrencyCode5`](../../doc/models/iso-4217-currency-code-5.md) | Optional | ISO 4217 currency code |
| `id` | [IBAN 2007 Identifier entity](../../doc/models/iban-2007-identifier-entity.md) \| [Generic Account Identification entity](../../doc/models/generic-account-identification-entity.md) \| nil | Optional | This is a container for one-of cases. |
| `branch` | [`BranchEntity1`](../../doc/models/branch-entity-1.md) | Optional | Branch details associated with this account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_generic_account_entity2 = PaymentGenericAccountEntity2.new(
  account_number: 'accountNumber8',
  account_type: AccountType3::RESTRICTEDLIFEINCOMEFUND,
  name: 'name4',
  currency_code: Iso4217CurrencyCode5::XAU,
  id: Iban2007IdentifierEntity.new(
    iban2007_id: 'iban2007Id4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

