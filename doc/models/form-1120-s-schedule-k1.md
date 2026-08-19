
# Form 1120 S Schedule K1

Shareholder's Share of Income, Deductions, Credits, etc., from Corporation (boxes A-B as issuer) to Shareholder (boxes E-F1 as recipient)

*This model accepts additional fields of type Object.*

## Structure

`Form1120SScheduleK1`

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
| `final_k_1` | `TrueClass \| FalseClass` | Optional | Final K-1 |
| `amended_k_1` | `TrueClass \| FalseClass` | Optional | Amended K-1 |
| `fiscal_year_begin` | `Date` | Optional | Fiscal year begin date |
| `fiscal_year_end` | `Date` | Optional | Fiscal year end date |
| `irs_center` | `String` | Optional | Box C, IRS Center where corporation filed return |
| `corporation_beginning_shares` | `Float` | Optional | Box D, Corporation's total number of shares, Beginning of tax year |
| `corporation_ending_shares` | `Float` | Optional | Box D, Corporation's total number of shares, End of tax year |
| `disregarded_entity_tin` | `String` | Optional | Box F2, Disregarded entity shareholder's TIN, if applicable |
| `disregarded_entity_name` | `String` | Optional | Box F2, Disregarded entity shareholder's Name, if applicable |
| `entity_type` | `String` | Optional | Box F3, What type of entity is this shareholder? |
| `percent_ownership` | `Float` | Optional | Box G, Current year allocation percentage |
| `beginning_shares` | `Float` | Optional | Box H, Shareholder's number of shares, Beginning of tax year |
| `ending_shares` | `Float` | Optional | Box H, Shareholder's number of shares, End of tax year |
| `beginning_loans` | `Float` | Optional | Box I, Loans from shareholder, Beginning of tax year |
| `ending_loans` | `Float` | Optional | Box I, Loans from shareholder, Ending of tax year |
| `ordinary_income` | `Float` | Optional | Box 1, Ordinary business income (loss) |
| `net_rental_real_estate_income` | `Float` | Optional | Box 2, Net rental real estate income (loss) |
| `other_rental_income` | `Float` | Optional | Box 3, Other net rental income (loss) |
| `interest_income` | `Float` | Optional | Box 4, Interest income |
| `ordinary_dividends` | `Float` | Optional | Box 5a, Ordinary dividends |
| `qualified_dividends` | `Float` | Optional | Box 5b, Qualified dividends |
| `royalties` | `Float` | Optional | Box 6, Royalties |
| `net_short_term_gain` | `Float` | Optional | Box 7, Net short-term capital gain (loss) |
| `net_long_term_gain` | `Float` | Optional | Box 8a, Net long-term capital gain (loss) |
| `collectibles_gain` | `Float` | Optional | Box 8b, Collectibles (28%) gain (loss) |
| `unrecaptured_1250_gain` | `Float` | Optional | Box 8c, Unrecaptured section 1250 gain |
| `net_1231_gain` | `Float` | Optional | Box 9, Net section 1231 gain (loss) |
| `other_income` | [`Array[CodeAndAmount]`](../../doc/models/code-and-amount.md) | Optional | Box 10, Other income (loss) |
| `section_179_deduction` | `Float` | Optional | Box 11, Section 179 deduction |
| `other_deductions` | [`Array[CodeAndAmount]`](../../doc/models/code-and-amount.md) | Optional | Box 12, Other deductions |
| `credits` | [`Array[CodeAndAmount]`](../../doc/models/code-and-amount.md) | Optional | Box 13, Credits |
| `schedule_k_3` | `TrueClass \| FalseClass` | Optional | Box 14, Schedule K-3 is attached |
| `amt_items` | [`Array[CodeAndAmount]`](../../doc/models/code-and-amount.md) | Optional | Box 15, Alternative minimum tax (AMT) items |
| `basis_items` | [`Array[CodeAndAmount]`](../../doc/models/code-and-amount.md) | Optional | Box 16, Items affecting shareholder basis |
| `other_info` | [`Array[CodeAndAmount]`](../../doc/models/code-and-amount.md) | Optional | Box 17, Other information |
| `multiple_at_risk_activities` | `TrueClass \| FalseClass` | Optional | Box 18, More than one activity for at-risk purposes |
| `multiple_passive_activities` | `TrueClass \| FalseClass` | Optional | Box 19, More than one activity for passive activity purposes |
| `k_1_supplemental` | [`K1Supplemental2`](../../doc/models/k1-supplemental-2.md) | Optional | Supplemental Information for Form 1120-S Schedule K-1 (S Corporation) |
| `k_1_statement_a` | [`K1StatementA2`](../../doc/models/k1-statement-a2.md) | Optional | Form 1120-S Schedule K-1 Statement A, Qualified Business Income (QBI) Pass-Through Entity Reporting |
| `k_1_statement_c` | [`K1StatementC2`](../../doc/models/k1-statement-c2.md) | Optional | Form 1120-S Schedule K-1 Statement C, Qualified Business Income (QBI) Pass-Through Entity Reporting, Patrons of Specified Agricultural and Horticultural Coooperatives |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
form_1120_s_schedule_k_1 = Form1120SScheduleK1.new(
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
  fiscal_year_begin: Date.iso8601('2021-07-15'),
  fiscal_year_end: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

