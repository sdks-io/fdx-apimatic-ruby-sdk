
# Form 1099 Int

Interest Income, from PAYER (1st-2nd boxes as issuer) to RECIPIENT (3rd-4th boxes)

*This model accepts additional fields of type Object.*

## Structure

`Form1099Int`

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
| `foreign_account_tax_compliance` | `TrueClass \| FalseClass` | Optional | FATCA filing requirement |
| `account_number` | `String` | Optional | Account number |
| `payer_rtn` | `String` | Optional | Payer's RTN |
| `interest_income` | `Float` | Optional | Box 1, Interest income |
| `early_withdrawal_penalty` | `Float` | Optional | Box 2, Early withdrawal penalty |
| `us_bond_interest` | `Float` | Optional | Box 3, Interest on U.S. Savings Bonds and Treasury obligations |
| `federal_tax_withheld` | `Float` | Optional | Box 4, Federal income tax withheld |
| `investment_expenses` | `Float` | Optional | Box 5, Investment expenses |
| `foreign_tax_paid` | `Float` | Optional | Box 6, Foreign tax paid |
| `foreign_country` | `String` | Optional | Box 7, Foreign country or U.S. possession |
| `tax_exempt_interest` | `Float` | Optional | Box 8, Tax-exempt interest |
| `specified_pab_interest` | `Float` | Optional | Box 9, Specified private activity bond interest |
| `market_discount` | `Float` | Optional | Box 10, Market discount |
| `bond_premium` | `Float` | Optional | Box 11, Bond premium |
| `us_bond_premium` | `Float` | Optional | Box 12, Bond premium on Treasury obligations |
| `tax_exempt_bond_premium` | `Float` | Optional | Box 13, Bond premium on tax-exempt bond |
| `cusip_number` | `String` | Optional | Box 14, Tax-exempt bond CUSIP no. |
| `state_and_local` | [`Array[StateAndLocalTaxWithholding]`](../../doc/models/state-and-local-tax-withholding.md) | Optional | Boxes 15-17, State and Local tax withholding |
| `foreign_incomes` | [`Array[DescriptionAndAmount]`](../../doc/models/description-and-amount.md) | Optional | Supplemental foreign income amount information (description is country) |
| `state_tax_exempt_income` | [`Array[DescriptionAndAmount]`](../../doc/models/description-and-amount.md) | Optional | Supplemental tax-exempt income by state (description is state) |
| `nominee_adjustment` | `Float` | Optional | Adjustment for interest received as nominee |
| `oid_adjustment` | `Float` | Optional | Adjustment for original issue discount |
| `bond_premium_adjustment` | `Float` | Optional | Adjustment for amortizable bond premium |
| `us_bond_premium_adjustment` | `Float` | Optional | Adjustment for amortizable bond premium on US obligations |
| `exempt_bond_premium_adjustment` | `Float` | Optional | Adjustment for amortizable bond premium on tax-exempt bonds |
| `private_activity_bond_adjustment` | `Float` | Optional | Adjustment for amortizable bond premium on specified private activity bonds |
| `accrued_interest_adjustment` | `Float` | Optional | Adjustment for accrued interest |
| `us_savings_bond_adjustment` | `Float` | Optional | Adjustment for US savings bond interest previously reported |
| `other_adjustment` | `Float` | Optional | Other adjustment |
| `second_tin_notice` | `TrueClass \| FalseClass` | Optional | Second TIN Notice |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
form_1099_int = Form1099Int.new(
  tax_year: 2023,
  corrected: false,
  account_id: 'accountId2',
  tax_form_id: 'taxFormId0',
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

