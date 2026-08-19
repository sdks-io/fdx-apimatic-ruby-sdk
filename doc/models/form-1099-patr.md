
# Form 1099 Patr

Taxable Distributions Received From Cooperatives, from PAYER (1st-2nd boxes as issuer) to RECIPIENT (3rd-4th boxes)

*This model accepts additional fields of type Object.*

## Structure

`Form1099Patr`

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
| `patronage_dividends` | `Float` | Optional | Box 1, Patronage dividends |
| `nonpatronage_distributions` | `Float` | Optional | Box 2, Nonpatronage distributions |
| `per_unit_retain_allocations` | `Float` | Optional | Box 3, Per-unit retain allocations |
| `federal_tax_withheld` | `Float` | Optional | Box 4, Federal income tax withheld |
| `redemption` | `Float` | Optional | Box 5, Redemption of nonqualified notices and retain allocations |
| `section_199_deduction` | `Float` | Optional | Box 6, Section 199A(g) deduction |
| `qualified_payments` | `Float` | Optional | Box 7, Qualified payments |
| `section_199_qualified_items` | `Float` | Optional | Box 8, Section 199A(a) qualified items |
| `section_199_sstb_items` | `Float` | Optional | Box 9, Section 199A(a) SSTB (Specified Service Trade or Business) items |
| `investment_credit` | `Float` | Optional | Box 10, Investment credit |
| `work_opportunity_credit` | `Float` | Optional | Box 11, Work opportunity credit |
| `other_credits_and_deductions` | `Float` | Optional | Box 12, Other credits and deductions |
| `form_8844_credit` | `Float` | Optional | Box 12 - Empowerment Zone Credit (Form 8844) |
| `form_8864_credit` | `Float` | Optional | Box 12 - Biodiesel and Renewable Diesel Fuels Credit (Form 8864) |
| `form_8896_credit` | `Float` | Optional | Box 12 - Low Sulfur Diesel Fuel Production Credit (Form 8896) |
| `form_8932_credit` | `Float` | Optional | Box 12 - Credit for Employer Differential Wage Payments (Form 8932) |
| `sulfur_deduction` | `Float` | Optional | Box 12 - EPA Sulfur Regulations Deduction Amount |
| `form_8941_credit` | `Float` | Optional | Box 12 - Credit for Small Employer Health Insurance Premiums (Form 8941) |
| `specified_coop` | `TrueClass \| FalseClass` | Optional | Box 13, Specified Cooperative |
| `state_and_local` | [`StateAndLocalTaxWithholding2`](../../doc/models/state-and-local-tax-withholding-2.md) | Optional | State and Local tax withholding, from IRS's IRIS schema |
| `second_tin_notice` | `TrueClass \| FalseClass` | Optional | Second TIN Notice |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
form_1099_patr = Form1099Patr.new(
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

