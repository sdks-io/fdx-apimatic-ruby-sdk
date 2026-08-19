
# Royalty Income Statement

Royalty Income Statement for IRS Form 1040 Schedule E

*This model accepts additional fields of type Object.*

## Structure

`RoyaltyIncomeStatement`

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
| `property_address` | [`TaxFormAddress1`](../../doc/models/tax-form-address-1.md) | Optional | Box 1a, Physical address of property (street, city, state, ZIP code) |
| `royalties` | `Float` | Optional | Box 3, Royalties received |
| `advertising` | `Float` | Optional | Box 5, Advertising |
| `auto` | `Float` | Optional | Box 6, Auto and travel |
| `cleaning` | `Float` | Optional | Box 7, Cleaning and maintenance |
| `commissions` | `Float` | Optional | Box 8, Commissions |
| `insurance` | `Float` | Optional | Box 9, Insurance |
| `legal` | `Float` | Optional | Box 10, Legal and other professional fees |
| `management_fees` | `Float` | Optional | Box 11, Management fees |
| `mortgage_interest` | `Float` | Optional | Box 12, Mortgage interest paid to banks, etc. |
| `vehicle_loan_interest` | `Float` | Optional | Box 13a, Vehicle loan interest |
| `other_interest` | `Float` | Optional | Box 13b, Other interest |
| `repairs` | `Float` | Optional | Box 14, Repairs |
| `supplies` | `Float` | Optional | Box 15, Supplies |
| `taxes` | `Float` | Optional | Box 16, Taxes |
| `utilities` | `Float` | Optional | Box 17, Utilities |
| `depletion_expense` | `Float` | Optional | Box 18, Depletion |
| `other_expenses` | [`Array[DescriptionAndAmount]`](../../doc/models/description-and-amount.md) | Optional | Box 19, Other expenses |
| `capital_expenditures` | [`Array[DateAndAmount]`](../../doc/models/date-and-amount.md) | Optional | Capital expenditures, for use in calculating Depreciation |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
royalty_income_statement = RoyaltyIncomeStatement.new(
  tax_year: 2023,
  corrected: false,
  account_id: 'accountId4',
  tax_form_id: 'taxFormId2',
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

