
# Form 1099 Misc

Miscellaneous Income, from PAYER (1st-9th boxes as issuer) to RECIPIENT (10th-17th boxes)

*This model accepts additional fields of type Object.*

## Structure

`Form1099Misc`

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
| `rents` | `Float` | Optional | Box 1, Rents |
| `royalties` | `Float` | Optional | Box 2, Royalties |
| `other_income` | `Float` | Optional | Box 3, Other income |
| `federal_tax_withheld` | `Float` | Optional | Box 4, Federal income tax withheld |
| `fishing_boat_proceeds` | `Float` | Optional | Box 5, Fishing boat proceeds |
| `medical_health_payment` | `Float` | Optional | Box 6, Medical and health care payments |
| `payer_direct_sales` | `TrueClass \| FalseClass` | Optional | Box 7, Payer made direct sales of $5,000 or more of consumer products to a buyer (recipient) for resale |
| `substitute_payments` | `Float` | Optional | Box 8, Substitute payments in lieu of dividends or interest |
| `crop_insurance` | `Float` | Optional | Box 9, Crop insurance proceeds |
| `second_tin_notice` | `TrueClass \| FalseClass` | Optional | Second TIN Notice |
| `gross_attorney` | `Float` | Optional | Box 10, Gross proceeds paid to an attorney |
| `fish_purchased` | `Float` | Optional | Box 11, Fish purchased for resale |
| `section_409_a_deferrals` | `Float` | Optional | Box 12, Section 409A deferrals |
| `tips` | `Float` | Optional | Box 13a, Cash tips |
| `occupation_codes` | `Array[String]` | Optional | Box 13b, Treasury Tipped Occupation Codes (TTOC) |
| `overtime` | `Float` | Optional | Box 14, Overtime compensation |
| `foreign_account_tax_compliance` | `TrueClass \| FalseClass` | Optional | FATCA filing requirement |
| `excess_golden` | `Float` | Optional | Excess golden parachute payments. Moved to 1099-NEC Box 3 for tax year 2025 |
| `non_qualified_deferred_compensation` | `Float` | Optional | Box 15, Nonqualified Deferred Compensation |
| `state_and_local` | [`Array[StateAndLocalTaxWithholding]`](../../doc/models/state-and-local-tax-withholding.md) | Optional | Boxes 16-18, State and Local tax withholding |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
form_1099_misc = Form1099Misc.new(
  tax_year: 2023,
  corrected: false,
  account_id: 'accountId8',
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
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

