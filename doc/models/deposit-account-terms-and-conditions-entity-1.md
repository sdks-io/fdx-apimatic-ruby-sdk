
# Deposit Account Terms and Conditions Entity 1

Any data elements which have been updated since original Terms and Conditions

*This model accepts additional fields of type Object.*

## Structure

`DepositAccountTermsAndConditionsEntity1`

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
| `monthly_account_fee` | `Float` | Optional | Fee for monthly account maintenance. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `account_closure_fee` | `Float` | Optional | Fee for account closure. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `account_inactivity_fee` | `Float` | Optional | Fee for account inactivity. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `incoming_transfer_fee` | `Float` | Optional | Fee for an incoming electronic funds transfer. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `incoming_wire_fee` | `Float` | Optional | Fee for an incoming wire transfer. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `nonsufficient_funds_fee` | `Float` | Optional | Fee for Non-Sufficient Funds (NSF), if a check or ACH transaction presented on account is returned unpaid. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `maximum_monthly_withdrawals` | `Integer` | Optional | Monthly cap on number of withdrawals which can made from account before incurring a fee |
| `excess_withdrawals_fee` | `Float` | Optional | Fee when monthly withdrawals exceed the maximum. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `overdraft_fee` | `Float` | Optional | Fee for an overdraft if item is paid. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `overdraft_fee_waiver_balance` | `Float` | Optional | De minimis waiver no. 1 for overdraft fee. Absolute dollar amount of the negative balance above which (i.e. for smaller negative balances) the overdraft fee is waived |
| `overdraft_fee_waiver_debit` | `Float` | Optional | De minimis waiver no. 2 for overdraft fee. Dollar amount of a debit transaction below which (i.e. for smaller transactions) the overdraft fee is waived |
| `daily_overdraft_fees_cap` | `Integer` | Optional | Daily cap on number of overdraft or NSF fees which can be charged to account |
| `overdraft_protection_fee` | `Float` | Optional | Fee for overdraft protection, an automatic sweep from a separate account to cover a transaction that would otherwise result in an overdraft. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `overdraft_opt_in_provision` | `TrueClass \| FalseClass` | Optional | Whether account permits consumer to opt-in to overdraft coverage on debit card or ATM card transactions |
| `overdraft_allowed` | `TrueClass \| FalseClass` | Optional | Whether account permits consumer to have overdrafts at all |
| `money_order_fee` | `Float` | Optional | Fee for a money order. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `cashiers_check_fee` | `Float` | Optional | Fee for a cashier's check. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `domestic_outgoing_wire_fee` | `Float` | Optional | Fee for an outgoing wire transfer (domestic). The value is zero if not charged on this account<br><br>**Default**: `0` |
| `international_outgoing_wire_fee` | `Float` | Optional | Fee for an outgoing wire transfer (international). The value is zero if not charged on this account<br><br>**Default**: `0` |
| `returned_payment_fee` | `Float` | Optional | Fee for a returned payment. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `fixed_finance_charge_fee` | `Float` | Optional | Fee for a fixed finance charge. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `check_redeposit_fee` | `Float` | Optional | Fee for return or re-deposit of a check. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `stop_payment_fee` | `Float` | Optional | Fee for a stop payment. The value is zero if not charged on this account<br><br>**Default**: `0` |
| `monthly_fee_waiver_direct_deposit` | `Float` | Optional | Amount of payroll direct deposit into account for which monthly maintenance fee is waived |
| `monthly_fee_waiver_balance` | `Float` | Optional | Account balance above which monthly maintenance fee is waived |
| `monthly_fee_waiver_balance_type` | `String` | Optional | Basis for assessing whether balance amount triggers maintenance fee waiver (average daily balance, average end-of-day balance, minimum end-of day balance) |
| `interest_rate_tiers` | [`Array[InterestRateTier]`](../../doc/models/interest-rate-tier.md) | Optional | The single APY for the account statement period or the possible APYs earned for different minimum balance amounts (in the current cycle). Sorted from lowest `minimumBalance` to highest<br><br>**Constraints**: *Minimum Items*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
deposit_account_terms_and_conditions_entity1 = DepositAccountTermsAndConditionsEntity1.new(
  effective_date: Date.iso8601('2021-07-15'),
  arbitration_provision: false,
  card_replacement_fee: 0,
  paper_statements_fee: 0,
  domestic_atm_fee: 0,
  foreign_atm_foreign_currency_advance_fee: 0,
  foreign_atm_us_dollar_advance_fee: 0,
  foreign_purchase_foreign_currency_fee: 0,
  monthly_account_fee: 0,
  account_closure_fee: 0,
  account_inactivity_fee: 0,
  incoming_transfer_fee: 0,
  incoming_wire_fee: 0,
  nonsufficient_funds_fee: 0,
  excess_withdrawals_fee: 0,
  overdraft_fee: 0,
  overdraft_protection_fee: 0,
  money_order_fee: 0,
  cashiers_check_fee: 0,
  domestic_outgoing_wire_fee: 0,
  international_outgoing_wire_fee: 0,
  returned_payment_fee: 0,
  fixed_finance_charge_fee: 0,
  check_redeposit_fee: 0,
  stop_payment_fee: 0,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

