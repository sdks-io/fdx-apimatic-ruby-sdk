
# Annuity Security Entity

An Annuity held on an investment account

*This model accepts additional fields of type Object.*

## Structure

`AnnuitySecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `earned_interest` | [`InterestRateEntity10`](../../doc/models/interest-rate-entity-10.md) | Optional | The periodic (usually monthly) interest rate earned on the account |
| `payout_type` | [`PayoutType2`](../../doc/models/payout-type-2.md) | Optional | Indicates type of payout such as immediate or deferred |
| `policy_product_type` | [`PolicyProductType2`](../../doc/models/policy-product-type-2.md) | Optional | The type of annuity product, e.g. Fixed or Variable |
| `payout_amount` | `Float` | Optional | Amount paid out, based on mode frequency |
| `payout_mode` | [`PayoutMode2`](../../doc/models/payout-mode-2.md) | Optional | Frequency of annuity payments |
| `payout_start_date` | `Date` | Optional | Date the payout starts |
| `payout_end_date` | `Date` | Optional | Date the payout ends |
| `number_modal_payouts` | `Integer` | Optional | Total number of payouts |
| `surrender_value` | `Float` | Optional | Cash surrender value (net) available if contract is surrendered |
| `payout_change_percentage` | `Float` | Optional | Percentage of the accumulated value to be paid to the payee each year; used exclusive of payoutChangeAmount |
| `payout_change_amount` | `Float` | Optional | Incremental modal amount (positive or negative) by which the payout amount will be changed; used exclusive of payoutPercentage |
| `period_certain_type` | [`PeriodCertainType2`](../../doc/models/period-certain-type-2.md) | Optional | The number of modal periods comprising the duration of the certain period of an annuity payout |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
annuity_security_entity = AnnuitySecurityEntity.new(
  earned_interest: InterestRateEntity10.new(
    rate: 186.4,
    rate_as_of: Date.iso8601('2016-03-13'),
    compounding_period: CompoundingPeriod3::ANNUALLY,
    prior_rate: 234.7,
    type: InterestRateType1::VARIABLE,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payout_type: PayoutType2::DEFERRED,
  policy_product_type: PolicyProductType2::FIXED,
  payout_amount: 209.5,
  payout_mode: PayoutMode2::DAILY,
  payout_start_date: Date.iso8601('2021-07-15'),
  payout_end_date: Date.iso8601('2021-07-15'),
  security_category: 'Annuity Security entity',
  fi_attributes: [
    FiAttributeEntity.new(
      name: 'name6',
      value: 'value8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    FiAttributeEntity.new(
      name: 'name6',
      value: 'value8',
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

