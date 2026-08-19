
# Line of Credit Account Terms and Conditions Entity

The static terms and conditions data elements for a loan or line of credit account

*This model accepts additional fields of type Object.*

## Structure

`LineOfCreditAccountTermsAndConditionsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `effective_date` | `Date` | Optional | Date that the document or content became effective |
| `arbitration_provision` | `TrueClass \| FalseClass` | Optional | A terms and conditions clause that requires the parties to resolve their disputes through an arbitration process. If `true`, the terms and conditions have an Arbitration Provision |
| `card_replacement_fee` | `Float` | Optional | Fee for replacement of debit or credit card (Rush order?). The value is zero if not charged on this account<br><br>**Default**: `0` |
| `paper_statements_fee` | `Float` | Optional | Fee for paper statements. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `domestic_atm_fee` | `Float` | Optional | Fee for ATM withdrawal or advance in account-holder's own country and currency. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `foreign_atm_foreign_currency_advance_fee` | `Float` | Optional | Fee for foreign transaction ATM withdrawal or advance in foreign currency. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `foreign_atm_us_dollar_advance_fee` | `Float` | Optional | Fee for foreign transaction ATM withdrawal or advance in US Dollars. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `foreign_purchase_foreign_currency_fee` | `Float` | Optional | Fee for foreign transaction purchase in foreign currency. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `transaction_limits` | [`Array[TransactionLimit]`](../../doc/models/transaction-limit.md) | Optional | The various maximum amounts on different types of account transactions<br><br>**Constraints**: *Minimum Items*: `1` |
| `promotions` | [`Array[PromotionEntity]`](../../doc/models/promotion-entity.md) | Optional | The promotions originally defined in Terms and Conditions or currently active on the account |
| `fi_attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | Array of Financial institution-specific attributes |
| `annual_membership_fee` | `Float` | Optional | Fee for annual membership. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `travel_membership_fee` | `Float` | Optional | Fee for travel membership. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `purchase_apr` | `Float` | Optional | Annual percentage rate (APR) for Purchases |
| `convenience_checks_fee` | `Float` | Optional | Fee for convenience checks (per set). The value is zero if not charged on this account<br><br>**Default**: `0` |
| `minimum_interest_charge` | `Float` | Optional | Minimum Interest Charge |
| `penalty_apr` | `Float` | Optional | Penalty annual percentage rate (APR) |
| `penalty_apr_applies` | `TrueClass \| FalseClass` | Optional | Whether or not consumer is paying the penalty annual percentage rate (APR) |
| `late_payment_fee` | `Float` | Optional | Fee for a late payment. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `overlimit_fee` | `Float` | Optional | Fee for an overlimit balance. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `balance_transfers_and_cash_advances` | [`Array[BalanceTransferOrCashAdvance]`](../../doc/models/balance-transfer-or-cash-advance.md) | Optional | Array of all the different categories of balance transfers and cash advances and their associated annual percentage rates (APRs) and fees |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
line_of_credit_account_terms_and_conditions_entity = LineOfCreditAccountTermsAndConditionsEntity.new(
  effective_date: Date.iso8601('2021-07-15'),
  arbitration_provision: false,
  card_replacement_fee: 0,
  paper_statements_fee: 0,
  domestic_atm_fee: 0,
  foreign_atm_foreign_currency_advance_fee: 0,
  foreign_atm_us_dollar_advance_fee: 0,
  foreign_purchase_foreign_currency_fee: 0,
  annual_membership_fee: 0,
  travel_membership_fee: 0,
  convenience_checks_fee: 0,
  late_payment_fee: 0,
  overlimit_fee: 0,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

