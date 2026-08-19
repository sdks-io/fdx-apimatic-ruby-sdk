
# Farm Income Statement

Farm Income Statement for IRS Form 1040 Schedule F

*This model accepts additional fields of type Object.*

## Structure

`FarmIncomeStatement`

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
| `crop_or_activity` | `String` | Optional | Box A, Principal crop or activity |
| `sales` | `Float` | Optional | Box 1a, Sales of livestock and other resale items |
| `cost_of_items_sold` | `Float` | Optional | Box 1b, Cost or other basis of livestock or other items |
| `sales_of_raised` | `Float` | Optional | Box 2, Sales of livestock, produce, grains, and other products you raised |
| `coop_distributions` | `Float` | Optional | Box 3a, Cooperative distributions |
| `ag_program_payments` | `Float` | Optional | Box 4a, Agricultural program payments |
| `ccc_loans` | `Float` | Optional | Box 5a, Commodity Credit Corporation (CCC) loans reported under election |
| `crop_insurance_proceeds` | `Float` | Optional | Box 6a, Crop insurance proceeds and federal crop disaster payments |
| `custom_hire_income` | `Float` | Optional | Box 7, Custom hire (machine work) income |
| `other_income` | [`Array[DescriptionAndAmount]`](../../doc/models/description-and-amount.md) | Optional | Box 8, Other income |
| `car_and_truck` | `Float` | Optional | Box 10, Car and truck expenses |
| `chemicals` | `Float` | Optional | Box 11, Chemicals |
| `conservation` | `Float` | Optional | Box 12, Conservation expenses |
| `custom_hire_expenses` | `Float` | Optional | Box 13, Custom hire (machine work) |
| `depreciation` | `Float` | Optional | Box 14, Depreciation |
| `employee_benefit_programs` | `Float` | Optional | Box 15, Employee benefit programs |
| `feed` | `Float` | Optional | Box 16, Feed |
| `fertilizers` | `Float` | Optional | Box 17, Fertilizers and lime |
| `freight` | `Float` | Optional | Box 18, Freight and trucking |
| `fuel` | `Float` | Optional | Box 19, Gasoline, fuel, and oil |
| `insurance` | `Float` | Optional | Box 20, Insurance (other than health) |
| `mortgage_interest` | `Float` | Optional | Box 21a, Mortgage interest |
| `vehicle_loan_interest` | `Float` | Optional | Box 21b, Vehicle loan interest |
| `other_interest` | `Float` | Optional | Box 21c, Other interest |
| `labor_hired` | `Float` | Optional | Box 22, Labor hired |
| `pension` | `Float` | Optional | Box 23, Pension and profit-sharing plans |
| `equipment_rent` | `Float` | Optional | Box 24a, Rent or lease: Vehicles, machinery, equipment |
| `other_rent` | `Float` | Optional | Box 24b, Rent or lease: Other |
| `repairs` | `Float` | Optional | Box 25, Repairs and maintenance |
| `seeds` | `Float` | Optional | Box 26, Seeds and plants |
| `storage` | `Float` | Optional | Box 27, Storage and warehousing |
| `supplies` | `Float` | Optional | Box 28, Supplies |
| `taxes` | `Float` | Optional | Box 29, Taxes |
| `utilities` | `Float` | Optional | Box 30, Utilities |
| `veterinary` | `Float` | Optional | Box 31, Veterinary, breeding, and medicine |
| `other_expenses` | [`Array[DescriptionAndAmount]`](../../doc/models/description-and-amount.md) | Optional | Box 32, Other expenses |
| `capital_expenditures` | [`Array[DateAndAmount]`](../../doc/models/date-and-amount.md) | Optional | Capital expenditures, for use in calculating Depreciation |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
farm_income_statement = FarmIncomeStatement.new(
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

