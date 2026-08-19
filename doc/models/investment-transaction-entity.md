
# Investment Transaction Entity

Specific transaction information

*This model accepts additional fields of type Object.*

## Structure

`InvestmentTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction_type` | [`InvestmentTransactionType2`](../../doc/models/investment-transaction-type-2.md) | Optional | The type of the transaction on the investment account |
| `shares` | `Float` | Optional | Required for stock, mutual funds. Number of shares (with decimals). Negative numbers indicate securities are being removed from the account |
| `face_value` | `Float` | Optional | Cash value for bonds |
| `price` | `Float` | Optional | Unit purchase price |
| `security_id` | `String` | Optional | Unique identifier of security |
| `security_id_type` | [`SecurityIdType1`](../../doc/models/security-id-type-1.md) | Optional | CINS, CMC, CME, CUSIP, ISIN, ITSA, NASDAQ, SEDOL, SICC, VALOR, WKN |
| `security_type` | [`InvestmentAssetType1`](../../doc/models/investment-asset-type-1.md) | Optional | The type of an investment account asset in this transaction. ANNUITY, BOND, CD, DEBT, DIGITALASSET, MUTUALFUND, OPTION, OTHER, STOCK, SWEEP |
| `symbol` | `String` | Optional | Ticker symbol |
| `markup` | `Float` | Optional | Portion of unit price that is attributed to the dealer markup |
| `commission` | `Float` | Optional | Transaction commission |
| `taxes` | `Float` | Optional | Taxes on the trade |
| `fees` | `Float` | Optional | Fees applied to the trade |
| `load` | `Float` | Optional | Load on the transaction |
| `inv_401_k_source` | [`Investment401KSourceType2`](../../doc/models/investment-401-k-source-type-2.md) | Optional | Source of money. One of PRETAX, AFTERTAX, MATCH, PROFITSHARING, ROLLOVER, OTHERVEST, OTHERNONVEST |
| `confirmation_number` | `String` | Optional | Confirmation number of the transaction |
| `fractional_cash` | `Float` | Optional | Cash for fractional units (used for stock splits) |
| `income_type` | [`IncomeType2`](../../doc/models/income-type-2.md) | Optional | Type of investment income. One of CGLONG (capital gains-long term), CGSHORT (capital gains-short term), MISC |
| `old_units` | `Float` | Optional | Number of shares before split |
| `split_ratio_numerator` | `Float` | Optional | Split ratio numerator |
| `split_ratio_denominator` | `Float` | Optional | Split ratio denominator |
| `new_units` | `Float` | Optional | Number of shares after split |
| `sub_account_sec` | [`SubAccountType1`](../../doc/models/sub-account-type-1.md) | Optional | Sub-account security Type. One of CASH, MARGIN, SHORT, OTHER |
| `sub_account_fund` | [`SubAccountType2`](../../doc/models/sub-account-type-2.md) | Optional | From which account money came in. One of CASH, MARGIN, SHORT, OTHER |
| `loan_id` | `String` | Optional | For 401k accounts only. This indicates the transaction was due to a loan or a loan repayment |
| `loan_principal` | `Float` | Optional | How much loan pre-payment is principal |
| `loan_interest` | `Float` | Optional | How much loan pre-payment is interest |
| `payroll_date` | `Date` | Optional | The date for the 401k transaction was obtained in payroll |
| `prior_year_contrib` | `TrueClass \| FalseClass` | Optional | Indicates this buy was made using prior year's contribution |
| `withholding` | `Float` | Optional | Federal tax withholding |
| `tax_exempt` | `TrueClass \| FalseClass` | Optional | Tax-exempt transaction |
| `gain` | `Float` | Optional | For sales |
| `state_withholding` | `Float` | Optional | State tax withholding |
| `penalty` | `Float` | Optional | Indicates amount withheld due to a penalty |
| `running_balance` | `Float` | Optional | Running balance of the position |
| `unit_price` | `Float` | Optional | Price per commonly-quoted unit. Share price for stocks, mutual funds, and others. Percentage of par for bonds. Per share (not contract) for options. Does not include markup or markdown |
| `units` | `Float` | Optional | For security-based actions other than stock splits, quantity. Shares for stocks, mutual funds, and others. Face value for bonds. Contracts for options |
| `unit_type` | [`UnitType1`](../../doc/models/unit-type-1.md) | Optional | SHARES, CURRENCY |
| `transaction_reason` | [`TransactionReason2`](../../doc/models/transaction-reason-2.md) | Optional | Reason for this transaction; CALL (the debt was called), SELL (the debt was sold), MATURITY (the debt reached maturity) |
| `accrued_interest` | `Float` | Optional | Accrued interest |
| `transfer_action` | [`InvestmentTransferActionDirection2`](../../doc/models/investment-transfer-action-direction-2.md) | Optional | Transfer direction |
| `position_type` | [`PositionType1`](../../doc/models/position-type-1.md) | Optional | LONG, SHORT |
| `digital_units` | `String` | Optional | Full precision unit number, unlimited digits after decimal point |
| `settlement_timestamp` | `DateTime` | Optional | When the trade settled |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
investment_transaction_entity = InvestmentTransactionEntity.new(
  transaction_type: InvestmentTransactionType2::RETURNOFCAPITAL,
  shares: 1.16,
  face_value: 212.32,
  price: 34.7,
  security_id: 'securityId2',
  payroll_date: Date.iso8601('2021-07-15'),
  settlement_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  account_id: 'accountId4',
  transaction_id: 'transactionId4',
  posted_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  transaction_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  description: 'description6',
  account_category: 'Investment Transaction entity',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

