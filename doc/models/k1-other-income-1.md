
# K1 Other Income 1

Schedule K-1 Supplemental Other Income Information

*This model accepts additional fields of type Object.*

## Structure

`K1OtherIncome1`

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
k_1_other_income1 = K1OtherIncome1.new(
  remic_taxable_income: 47.88,
  remic_excess_inclusion: 165.9,
  remic_section212: 52.42,
  recoveries: 64.4,
  gambling_winnings: 211.2,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

