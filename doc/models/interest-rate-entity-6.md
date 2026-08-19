
# Interest Rate Entity 6

The periodic interest rate on the line of credit

*This model accepts additional fields of type Object.*

## Structure

`InterestRateEntity6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `rate` | `Float` | Optional | Current interest rate value |
| `rate_as_of` | `Date` | Optional | Date of change to the current interest rate value |
| `compounding_period` | [`CompoundingPeriod3`](../../doc/models/compounding-period-3.md) | Optional | One of `DAILY`, `WEEKLY`, `BIWEEKLY`, `SEMIMONTHLY`, `MONTHLY`, `SEMIANNUALLY`, `ANNUALLY` |
| `prior_rate` | `Float` | Optional | Prior interest rate value, if any, before change on AsOf date |
| `type` | [`InterestRateType1`](../../doc/models/interest-rate-type-1.md) | Optional | One of `FIXED`, `INDEXED` or `VARIABLE` |
| `index` | `String` | Optional | If an INDEXED rate, the name of the index to which the rate is tied: `EONIA`, `EURIBOR`, `EURREPO`, `FEFUND`, `LIBOR`, `PRIME`, `SOFR`, `SONIA`, etc. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
interest_rate_entity6 = InterestRateEntity6.new(
  rate: 149.14,
  rate_as_of: Date.iso8601('2021-07-15'),
  compounding_period: CompoundingPeriod3::BIWEEKLY,
  prior_rate: 15.96,
  type: InterestRateType1::FIXED,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

