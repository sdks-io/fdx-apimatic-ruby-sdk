
# Digital Asset Detail Irs Form 1099 Da

Tax information for a single digital asset transaction. If reported on Form 1099-B, use Tax1099B and SecurityDetail instead

*This model accepts additional fields of type Object.*

## Structure

`DigitalAssetDetailIrsForm1099Da`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `adjustment_codes` | [`Array[CodeAndAmount]`](../../doc/models/code-and-amount.md) | Optional | Other adjustments (code and amount) |
| `incomplete` | `TrueClass \| FalseClass` | Optional | This transaction is known to contain incomplete information |
| `exception_1` | `TrueClass \| FalseClass` | Optional | This transaction is to be reported on Form 1040 Schedule D, either line 1a for short-term transactions or line 8a for long-term transactions |
| `tax_statement_id` | `String` | Optional | ID for a PDF statement delivered in this `TaxStatementList` adjacent to this tax form, which would contain the full details of the multiple transactions of this `DigitalAssetDetail` record<br><br>**Constraints**: *Maximum Length*: `256` |
| `multiple` | `TrueClass \| FalseClass` | Optional | This transaction represents multiple transactions reported on a separate statement under Exception 2. Code M is shown on Form 8949 column (f) |
| `cusip` | `String` | Optional | CUSIP number or other applicable ID number of the digital asset |
| `checkbox_on_form_8949` | `String` | Optional | Applicable checkbox on Form 8949. Use code `G`, `H`, `J`, `K` or `Y`. |
| `digital_asset_code` | `String` | Optional | Box 1a, Code for digital asset. The 9 alphanumeric characters of the Digital Token Identification Foundation (DTIF) code associated with the name of the digital asset shown in box 1b for which the amounts are being reported. If the digital asset is not registered with DTIF, enter `999999999`<br><br>**Default**: `'999999999'`<br><br>**Constraints**: *Minimum Length*: `9`, *Maximum Length*: `9` |
| `digital_asset_name` | `String` | Optional | Box 1b, Name of digital asset as registered with the Digital Token Identification Foundation (DTIF) for the digital asset code in box 1a |
| `units` | `String` | Optional | Box 1c, Number of digital asset units sold, exchanged or disposed of in the transaction up to 18 decimal places |
| `date_acquired` | `Date` | Optional | Box 1d, The original date the assets were acquired |
| `various_dates_acquired` | `TrueClass \| FalseClass` | Optional | Whether Form 8949 should reflect various acquisition dates |
| `date_of_sale` | `Date` | Optional | Box 1e, Date sold or disposed |
| `proceeds` | `Float` | Optional | Box 1f, Total proceeds (not price per unit) |
| `cost_basis` | `Float` | Optional | Box 1g, Cost or other basis |
| `accrued_market_discount` | `Float` | Optional | Box 1h, Amount of accrued market discount |
| `wash_sale_loss_disallowed` | `Float` | Optional | Box 1i, Wash sale loss disallowed |
| `basis_reported` | `TrueClass \| FalseClass` | Optional | Box 2, Whether basis was reported to IRS |
| `gross_or_net` | [`SaleProceedsType3`](../../doc/models/sale-proceeds-type-3.md) | Optional | Box 3a, Reported to IRS: GROSS or NET proceeds |
| `qof` | `TrueClass \| FalseClass` | Optional | Box 3b, Proceeds from Qualified Opportunity Fund (QOF) |
| `federal_tax_withheld` | `Float` | Optional | Box 4, Federal income tax withheld |
| `loss_not_allowed` | `TrueClass \| FalseClass` | Optional | Box 5, True if loss is not allowed based on proceeds |
| `long_or_short` | [`SaleTermType1`](../../doc/models/sale-term-type-1.md) | Optional | Box 6, Gain or loss was LONG or SHORT |
| `ordinary` | `TrueClass \| FalseClass` | Optional | Box 6, Whether gain or loss was Ordinary |
| `cash` | `TrueClass \| FalseClass` | Optional | Box 7, Whether proceeds in 1f are only cash |
| `customer_information` | `TrueClass \| FalseClass` | Optional | Box 8, Whether broker relied on customer-provided acquisition information |
| `noncovered_security` | `TrueClass \| FalseClass` | Optional | Box 9, Whether digital asset is a noncovered security |
| `stablecoin_proceeds` | `TrueClass \| FalseClass` | Optional | Box 11a, Whether aggregate gross proceeds in 1f are qualifying stablecoins |
| `nft_proceeds` | `TrueClass \| FalseClass` | Optional | Box 11a, Whether aggregate gross proceeds in 1f are specified Non-Fungible Tokens (NFTs) |
| `number_of_transactions` | `Float` | Optional | Box 11b, The number of transactions if aggregate gross proceeds in 11a are qualifying stablecoins or specified NFTs |
| `first_sale_proceeds` | `Float` | Optional | Box 11c, For reporting the sale of specified NFTs, amount of the gross proceeds that are attributable to first sales by creator or minter, not entered in Box 1f |
| `units_transferred_in` | `String` | Optional | Box 12a, The number of units transferred into custodial account, up to 18 decimal places Deprecated and no longer used beginning tax year 2026. Use array instead |
| `number_units_transferred_in` | `Array[String]` | Optional | Box 12a, Array of the number of units transferred into custodial account, each up to 18 decimal places |
| `transfer_in_date` | `Date` | Optional | Box 12b, If transferred in, the transfer-in date |
| `state_and_local` | [`Array[StateAndLocalTaxWithholding]`](../../doc/models/state-and-local-tax-withholding.md) | Optional | Boxes 14-16, State and Local tax withholding |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
digital_asset_detail_irs_form_1099_da = DigitalAssetDetailIrsForm1099Da.new(
  adjustment_codes: [
    CodeAndAmount.new(
      code: 'code8',
      amount: 9.22,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  incomplete: false,
  exception1: false,
  tax_statement_id: 'taxStatementId0',
  multiple: false,
  digital_asset_code: '999999999',
  date_acquired: Date.iso8601('2021-07-15'),
  date_of_sale: Date.iso8601('2021-07-15'),
  transfer_in_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

