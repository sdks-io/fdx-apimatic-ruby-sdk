
# Business Income Statement

Business Income Statement for IRS Form 1040 Schedule C

*This model accepts additional fields of type Object.*

## Structure

`BusinessIncomeStatement`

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
| `business_name` | `String` | Optional | Box C, Business name |
| `sales` | `Float` | Optional | Box 1, Gross receipts or sales |
| `returns` | `Float` | Optional | Box 2, Returns and allowances |
| `other_income` | [`Array[DescriptionAndAmount]`](../../doc/models/description-and-amount.md) | Optional | Box 6, Other income, including federal and state gasoline or fuel tax credit or refund |
| `advertising` | `Float` | Optional | Box 8, Advertising |
| `car_and_truck` | `Float` | Optional | Box 9, Car and truck expenses |
| `commissions` | `Float` | Optional | Box 10, Commissions and fees |
| `contract_labor` | `Float` | Optional | Box 11, Contract labor |
| `depletion` | `Float` | Optional | Box 12, Depletion |
| `depreciation` | `Float` | Optional | Box 13, Depreciation |
| `employee_benefits` | `Float` | Optional | Box 14, Employee benefit programs |
| `insurance` | `Float` | Optional | Box 15, Insurance |
| `mortgage_interest` | `Float` | Optional | Box 16a, Mortgage interest |
| `vehicle_loan_interest` | `Float` | Optional | Box 16b, Vehicle loan interest |
| `other_interest` | `Float` | Optional | Box 16c, Other interest |
| `legal` | `Float` | Optional | Box 17, Legal and professional services |
| `office` | `Float` | Optional | Box 18, Office expense |
| `pension` | `Float` | Optional | Box 19, Pension and profit-sharing plans |
| `equipment_rent` | `Float` | Optional | Box 20a, Equipment rent |
| `other_rent` | `Float` | Optional | Box 20b, Other rent |
| `repairs` | `Float` | Optional | Box 21, Repairs and maintenance |
| `supplies` | `Float` | Optional | Box 22, Supplies |
| `taxes` | `Float` | Optional | Box 23, Taxes and licenses |
| `travel` | `Float` | Optional | Box 24a, Travel |
| `meals` | `Float` | Optional | Box 24b, Deductible meals |
| `utilities` | `Float` | Optional | Box 25, Utilities |
| `wages` | `Float` | Optional | Box 26, Wages |
| `other_expenses` | [`Array[DescriptionAndAmount]`](../../doc/models/description-and-amount.md) | Optional | Box 27, Other expenses |
| `beginning_inventory` | `Float` | Optional | Box 35, Inventory at beginning of year |
| `purchases` | `Float` | Optional | Box 36, Purchases |
| `cost_of_labor` | `Float` | Optional | Box 37, Cost of labor |
| `materials` | `Float` | Optional | Box 38, Materials and supplies |
| `other_costs` | [`Array[DescriptionAndAmount]`](../../doc/models/description-and-amount.md) | Optional | Box 39, Other costs |
| `ending_inventory` | `Float` | Optional | Box 41, Inventory at end of year |
| `capital_expenditures` | [`Array[DateAndAmount]`](../../doc/models/date-and-amount.md) | Optional | Capital expenditures, for use in calculating Depreciation |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
business_income_statement = BusinessIncomeStatement.new(
  tax_year: 2023,
  corrected: false,
  account_id: 'accountId6',
  tax_form_id: 'taxFormId6',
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

