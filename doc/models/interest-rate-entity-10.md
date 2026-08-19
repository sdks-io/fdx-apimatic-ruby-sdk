
# Interest Rate Entity 10

The periodic (usually monthly) interest rate earned on the account

*This model accepts additional fields of type Object.*

## Structure

`InterestRateEntity10`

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
interest_rate_entity10 = InterestRateEntity10.new(
  rate: 201.12,
  rate_as_of: Date.iso8601('2021-07-15'),
  compounding_period: CompoundingPeriod3::SEMIANNUALLY,
  prior_rate: 219.98,
  type: InterestRateType1::VARIABLE,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

