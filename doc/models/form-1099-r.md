
# Form 1099 R

Distributions from Pensions, Annuities, Retirement or Profit-Sharing Plans, IRAs, Insurance Contracts, etc., from PAYER (1st-9th boxes as issuer) to RECIPIENT (10th-17th boxes)

*This model accepts additional fields of type Object.*

## Structure

`Form1099R`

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
| `recipient_account_number` | `String` | Optional | Account number |
| `gross_distribution` | `Float` | Optional | Box 1, Gross distribution |
| `taxable_amount` | `Float` | Optional | Box 2a, Taxable amount |
| `taxable_amount_not_determined` | `TrueClass \| FalseClass` | Optional | Box 2b, Taxable amount not determined |
| `total_distribution` | `TrueClass \| FalseClass` | Optional | Box 2b, Total distribution |
| `capital_gain` | `Float` | Optional | Box 3, Capital gain (included in box 2a) |
| `federal_tax_withheld` | `Float` | Optional | Box 4, Federal income tax withheld |
| `employee_contributions` | `Float` | Optional | Box 5, Employee contributions / designated Roth contribution or insurance premiums |
| `net_unrealized_appreciation` | `Float` | Optional | Box 6, Net unrealized appreciation (NUA) in employer's securities |
| `distribution_codes` | `Array[String]` | Optional | Box 7a, Distribution codes |
| `ira_sep_simple` | `TrueClass \| FalseClass` | Optional | Box 7b, IRA/SEP/SIMPLE |
| `trump_account` | `TrueClass \| FalseClass` | Optional | Box 7c, Trump account |
| `earnings` | `Float` | Optional | Box 7d, Earnings on excess contributions |
| `other_amount` | `Float` | Optional | Box 8a, Other |
| `other_percent` | `Float` | Optional | Box 8b, Percentage of annuity contract |
| `your_percent_of_total` | `Float` | Optional | Box 9a, Your percent of total distribution |
| `total_employee_contributions` | `Float` | Optional | Box 9b, Total employee contributions |
| `allocable_to_irr` | `Float` | Optional | Box 10, Amount allocable to IRR within 5 years |
| `first_year_of_roth` | `Integer` | Optional | Box 11, First year of designated Roth contributions. A four-digit year. (Like `TaxYear` definition, but lower minimum since first year of Roth IRAs was 1997)<br><br>**Constraints**: `>= 1997`, `<= 2050` |
| `foreign_account_tax_compliance` | `TrueClass \| FalseClass` | Optional | Box 12, FATCA filing requirement |
| `date_of_payment` | `Date` | Optional | Box 13, Date of payment |
| `state_and_local` | [`Array[StateAndLocalTaxWithholding]`](../../doc/models/state-and-local-tax-withholding.md) | Optional | Boxes 14-19, State and Local tax withholding |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
form_1099_r = Form1099R.new(
  tax_year: 2023,
  corrected: false,
  account_id: 'accountId2',
  tax_form_id: 'taxFormId4',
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
  first_year_of_roth: 2020,
  date_of_payment: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

