
# K1 Other Income

Supplemental other income information for Form 1065 Schedule K-1 box 11 code F and 1120-S Schedule K-1 box 10 code I

*This model accepts additional fields of type Object.*

## Structure

`K1OtherIncome`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `remic_taxable_income` | `Float` | Optional | Real Estate Mortgage Investment Conduit (REMIC) taxable income (loss) included in 1065 K-1 box 11 code A or 1120-S K-1 box 10 code A |
| `remic_excess_inclusion` | `Float` | Optional | Real Estate Mortgage Investment Conduit (REMIC) excess inclusion included in 1065 K-1 box 11 code A or 1120-S K-1 box 10 code A |
| `remic_section_212` | `Float` | Optional | Real Estate Mortgage Investment Conduit (REMIC) section 212 expenses included in 1065 K-1 box 11 code A or 1120-S K-1 box 10 code A |
| `recoveries` | `Float` | Optional | Recoveries of tax benefit items |
| `gambling_winnings` | `Float` | Optional | Gambling winnings included in 1065 K-1 box 11 code F or 1120-S K-1 box 10 code I |
| `gambling_losses` | `Float` | Optional | Gambling losses included in 1065 K-1 box 11 code F or 1120-S K-1 box 10 code I |
| `section_751_b` | `Float` | Optional | Section 751(b) receivables, inventory |
| `specially_allocated_ordinary` | `Float` | Optional | Specially allocated ordinary gain (loss) included in 1065 K-1 box 11 code F or 1120-S K-1 box 10 code I |
| `specially_allocated_short_term` | `Float` | Optional | Specially allocated net short-term capital gain (loss) included in 1065 K-1 box 11 code F or 1120-S K-1 box 10 code I |
| `specially_allocated_long_term` | `Float` | Optional | Specially allocated net long-term capital gain (loss) included in 1065 K-1 box 11 code F or 1120-S K-1 box 10 code I |
| `specially_allocated_28_percent` | `Float` | Optional | Specially allocated 28% rate included in net long-term gain (loss) included in 1065 K-1 box 11 code F or 1120-S K-1 box 10 code I |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
k_1_other_income = K1OtherIncome.new(
  remic_taxable_income: 72.28,
  remic_excess_inclusion: 190.3,
  remic_section212: 76.82,
  recoveries: 167.2,
  gambling_winnings: 235.6,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

