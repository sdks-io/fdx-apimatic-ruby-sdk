
# Form 1042 S

Foreign Person's U.S. Source Income Subject to Withholding, from WithholdingAgent (boxes 12a-e, 12g-m) to Recipient (boxes 13a, 13c-n, 13p as form1042Recipient)

*This model accepts additional fields of type Object.*

## Structure

`Form1042S`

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
| `form_id` | `String` | Optional | Unique form identifier<br><br>**Constraints**: *Maximum Length*: `10` |
| `amended` | `TrueClass \| FalseClass` | Optional | Amended |
| `amendment_number` | `Integer` | Optional | Amendment number |
| `income_type_code` | `String` | Optional | Box 1, Income code |
| `gross_income` | `Float` | Optional | Box 2, Gross income |
| `chapter_indicator` | `String` | Optional | Box 3, Chapter indicator, either '3' or '4' |
| `ch_3_exemption_code` | `String` | Optional | Box 3a, Exemption code |
| `ch_3_tax_rate` | `Float` | Optional | Box 3b, Tax rate |
| `ch_4_exemption_code` | `String` | Optional | Box 4a, Exemption code |
| `ch_4_tax_rate` | `Float` | Optional | Box 4b, Tax rate |
| `withholding_allowance` | `Float` | Optional | Box 5, Withholding allowance |
| `net_income` | `Float` | Optional | Box 6, Net income |
| `federal_tax_withheld` | `Float` | Optional | Box 7a, Federal tax withheld |
| `escrow_procedures_applied` | `TrueClass \| FalseClass` | Optional | Box 7b, Check if federal tax withheld was not deposited with the IRS because escrow procedures were applied |
| `subsequent_year` | `TrueClass \| FalseClass` | Optional | Box 7c, Check if withholding occurred in subsequent year with respect to a partnership interest |
| `revised_reporting` | `TrueClass \| FalseClass` | Optional | Box 7d, Check if you are a qualified intermediary, withholding foreign partnership, or withholding foreign trust revising its reporting on Form 1042-S to report to a specific recipient. Added for tax year 2025 |
| `other_agents_tax_withheld` | `Float` | Optional | Box 8, Tax withheld by other agents |
| `recipient_repaid_amount` | `Float` | Optional | Box 9, Overwithheld tax repaid to recipient pursuant to adjustment procedures |
| `total_tax_withholding_credit` | `Float` | Optional | Box 10, Total withholding credit (combine boxes 7a, 8, and 9) |
| `withholding_agent_tax_paid` | `Float` | Optional | Box 11, Tax paid by withholding agent (amounts not withheld) |
| `withholding_agent` | [`Form1042SAgent1`](../../doc/models/form-1042-s-agent-1.md) | Optional | Boxes 12a-e & 12g-m, Withholding agent |
| `withholding_agent_country` | `String` | Optional | Box 12f, IRS country code for Withholding Agent. See [IRS Country Codes](https://www.irs.gov/e-file-providers/country-codes) |
| `form_1042_recipient` | [`Form1042SRecipient1`](../../doc/models/form-1042-s-recipient-1.md) | Optional | Boxes 13a, 13c-n, 13p, Recipient for Form 1042-S |
| `recipient_country` | `String` | Optional | Box 13b, IRS country code for Recipient. See [IRS Country Codes](https://www.irs.gov/e-file-providers/country-codes) |
| `account_number` | `String` | Optional | Box 13o, Recipient account number |
| `primary` | [`Form1042SAgent2`](../../doc/models/form-1042-s-agent-2.md) | Optional | Boxes 14a-b, Primary Withholding Agent |
| `prorata_basis_reporting` | `TrueClass \| FalseClass` | Optional | Box 15, Check if pro-rata basis reporting |
| `intermediary` | [`Form1042SAgent3`](../../doc/models/form-1042-s-agent-3.md) | Optional | Boxes 15a-e, 15g-m, Intermediary or flow thru entity |
| `intermediary_country` | `String` | Optional | Box 15f, IRS country code for Intermediary. See [IRS Country Codes](https://www.irs.gov/e-file-providers/country-codes) |
| `payer` | [`Form1042SAgent4`](../../doc/models/form-1042-s-agent-4.md) | Optional | Boxes 16a-e, Payer |
| `state_and_local` | [`StateAndLocalTaxWithholding1`](../../doc/models/state-and-local-tax-withholding-1.md) | Optional | Box 17, State and Local tax withholding |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
form_1042_s = Form1042S.new(
  tax_year: 2023,
  corrected: false,
  account_id: 'accountId6',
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

