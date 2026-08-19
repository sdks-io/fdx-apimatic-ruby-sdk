
# Interest Rate Tier

The rate offered on account whose minimum balance within the statement period meets or exceeds the tier's `minimumBalance` (and not also the `minimumBalance` of a higher tier)

*This model accepts additional fields of type Object.*

## Structure

`InterestRateTier`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `apy` | `Float` | Optional | The annual percentage yield (APY): the effective yield from interest, including compounding, as a percentage |
| `minimum_balance` | `Float` | Optional | The minimum balance that the account must hold to earn the rate in this tier |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
interest_rate_tier = InterestRateTier.new(
  apy: 4.24,
  minimum_balance: 201.22,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

