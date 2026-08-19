
# Form 1099 Div

Dividends and Distributions, from PAYER (1st-2nd boxes as issuer) to RECIPIENT (3rd-6th boxes)

*This model accepts additional fields of type Object.*

## Structure

`Form1099Div`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tax_year` | `Integer` | Optional | Year for which taxes are being paid<br><br>**Constraints**: `>= 2018`, `<= 2050` |
| `corrected` | `TrueClass \| FalseClass` | Optional | True to indicate this is a corrected tax form |
| `account_id` | `String` | Optional | Long-term persistent identity of the source account. Not the account number<br><br>**Constraints**: *Maximum Length*: `256` |
| `tax_form_id` | `String` | Optional | Long-term persistent id for this tax form. Depending upon the data provider, this may be the same id as the enclosing tax statement id, or this may be a different id, or this id may be omitted.<br><br>**Constraints**: *Maximum Length*: `256` |
| `tax_form_date` | `Date` | Optional | Date of production or delivery of the tax form |
| `additional_information` | `String` | Optional | Additional explanation text or content about this tax form |
| `tax_form_type` | [`TypeFormType1`](../../doc/models/type-form-type-1.md) | Optional | Enumerated name of the tax form entity e.g. "TaxW2" |
| `issuer` | [`TaxParty8`](../../doc/models/tax-party-8.md) | Optional | Issuer's name, address, phone, and TIN. Issuer data need only be transmitted on enclosing TaxStatement, if it is the same on all its included tax forms. |
| `recipient` | [`TaxParty1`](../../doc/models/tax-party-1.md) | Optional | Recipient's name, address, phone, and TIN. Recipient data need only be transmitted on enclosing TaxStatement, if it is the same on all its included tax forms. |
| `attributes` | [`Array[TaxFormAttribute]`](../../doc/models/tax-form-attribute.md) | Optional | Additional attributes for this tax form when defined fields are not available. Some specific additional attributes already defined by providers: Fields required by [IRS FIRE](https://www.irs.gov/e-file-providers/filing-information-returns-electronically-fire): Name Control, Type of Identification Number (EIN, SSN, ITIN, ATIN). (ATIN is tax ID number for pending adoptions.) Tax form provider field for taxpayer notification: Recipient Email Address. |
| `error` | [`Error2`](../../doc/models/error-2.md) | Optional | Present if an error was encountered while retrieving this form |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | Links to retrieve this form as data or image, or to invoke other APIs |
| `account_number` | `String` | Optional | Account number |
| `ordinary_dividends` | `Float` | Optional | Box 1a, Total ordinary dividends |
| `qualified_dividends` | `Float` | Optional | Box 1b, Qualified dividends |
| `qualified_dividends_not_eligible` | `Float` | Optional | Portion of qualified dividends not eligible for capital gains rates due to not meeting holding period requirements, if known |
| `total_capital_gain` | `Float` | Optional | Box 2a, Total capital gain distributions |
| `unrecaptured_1250_gain` | `Float` | Optional | Box 2b, Unrecaptured Section 1250 gain |
| `section_1202_gain` | `Float` | Optional | Box 2c, Section 1202 gain |
| `collectibles_gain` | `Float` | Optional | Box 2d, Collectibles (28%) gain |
| `section_897_dividends` | `Float` | Optional | Box 2e, Section 897 ordinary dividends |
| `section_897_capital_gain` | `Float` | Optional | Box 2f, Section 897 capital gain |
| `non_taxable_distribution` | `Float` | Optional | Box 3, Nondividend distributions |
| `federal_tax_withheld` | `Float` | Optional | Box 4, Federal income tax withheld |
| `section_199_a_dividends` | `Float` | Optional | Box 5, Section 199A dividends |
| `investment_expenses` | `Float` | Optional | Box 6, Investment expenses |
| `foreign_tax_paid` | `Float` | Optional | Box 7, Foreign tax paid |
| `foreign_country` | `String` | Optional | Box 8, Foreign country or U.S. possession |
| `cash_liquidation` | `Float` | Optional | Box 9, Cash liquidation distributions |
| `non_cash_liquidation` | `Float` | Optional | Box 10, Noncash liquidation distributions |
| `foreign_account_tax_compliance` | `TrueClass \| FalseClass` | Optional | Box 11, FATCA filing requirement |
| `tax_exempt_interest_dividend` | `Float` | Optional | Box 12, Exempt-interest dividends |
| `specified_pab_interest_dividend` | `Float` | Optional | Box 13, Specified private activity bond interest dividends |
| `state_and_local` | [`Array[StateAndLocalTaxWithholding]`](../../doc/models/state-and-local-tax-withholding.md) | Optional | Boxes 14-16, State and Local tax withholding |
| `foreign_incomes` | [`Array[DescriptionAndAmount]`](../../doc/models/description-and-amount.md) | Optional | Foreign income information, with country name or country code as description and total foreign income as amount. Deprecated and replaced with foreignSourceIncomes array of ForeignSourceDividendIncome in FDX Summer Release 2026 |
| `foreign_source_incomes` | [`Array[ForeignSourceDividendIncome]`](../../doc/models/foreign-source-dividend-income.md) | Optional | Details of income types from foreign sources into qualifiedDividends, nonQualifiedDividends and capitalGains |
| `state_tax_exempt_incomes` | [`Array[DescriptionAndAmount]`](../../doc/models/description-and-amount.md) | Optional | State tax exempt income information, with state code or name as description and state tax exempt income as amount |
| `tax_exempt_incomes` | [`Array[TaxExemptIncomeStateAllocation]`](../../doc/models/tax-exempt-income-state-allocation.md) | Optional | Tax exempt income by fund information |
| `us_security_incomes` | [`Array[UsGovernmentSecurityIncome]`](../../doc/models/us-government-security-income.md) | Optional | Details of earnings from US government securities |
| `second_tin_notice` | `TrueClass \| FalseClass` | Optional | Second TIN Notice |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
form_1099_div = Form1099Div.new(
  tax_year: 2023,
  corrected: false,
  account_id: 'accountId4',
  tax_form_id: 'taxFormId8',
  tax_form_date: Date.iso8601('2021-07-15'),
  attributes: [
    TaxFormAttribute.new(
      name: 'nameControl',
      value: 'WILC',
      box_number: 'boxNumber2',
      code: 'code2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    TaxFormAttribute.new(
      name: 'recipientIdType',
      value: 'EIN',
      box_number: 'boxNumber2',
      code: '1',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    TaxFormAttribute.new(
      name: 'recipientIdType',
      value: 'SSN',
      box_number: 'boxNumber2',
      code: '2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    TaxFormAttribute.new(
      name: 'recipientIdType',
      value: 'ITIN',
      box_number: 'boxNumber2',
      code: '2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    TaxFormAttribute.new(
      name: 'recipientIdType',
      value: 'ATIN',
      box_number: 'boxNumber2',
      code: '2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

