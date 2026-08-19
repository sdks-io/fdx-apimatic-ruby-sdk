
# Promotion Entity

The promotions originally defined in Ts & Cs or currently active for a promotion on a loan or line of credit account

*This model accepts additional fields of type Object.*

## Structure

`PromotionEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | Defined or active Promotion Type |
| `balance` | `Float` | Optional | Defined or active Promotion balance |
| `promotion_apr` | `Float` | Optional | Current annual percentage rate (APR) for defined or active Promotion |
| `balance_subject_to_interest_rate` | `Float` | Optional | Defined or active Promotion balance subject to Interest Rate |
| `days_in_billing_cycle` | `Integer` | Optional | Defined or active Promotion - Days in Billing Cycle |
| `interest_charge` | `Float` | Optional | Defined or active Promotion - Interest Charge |
| `start_date` | `Date` | Optional | Defined or active Promotion - Start Date |
| `end_date` | `Date` | Optional | Defined or active Promotion - End Date |
| `transaction_date` | `Date` | Optional | Defined or active Promotion -  Transaction Date |
| `special_terms_end_date` | `Date` | Optional | Defined or active Promotion - Special Terms End Date |
| `balance_subject_to_deferred_interest` | `Float` | Optional | Defined or active Promotion - Balance Subject to Deferred Interest |
| `deferred_interest_charge` | `Float` | Optional | Defined or active Promotion - Deferred Interest Charge |
| `special_terms_balance` | `Float` | Optional | Defined or active Promotion - Special Terms Balance |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
promotion_entity = PromotionEntity.new(
  type: 'type6',
  balance: 69.08,
  promotion_apr: 212.1,
  balance_subject_to_interest_rate: 51.72,
  days_in_billing_cycle: 190,
  start_date: Date.iso8601('2021-07-15'),
  end_date: Date.iso8601('2021-07-15'),
  transaction_date: Date.iso8601('2021-07-15'),
  special_terms_end_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

