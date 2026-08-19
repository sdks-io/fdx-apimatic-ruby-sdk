
# Time and Occurrence Based Transfer Limits

The transfer amount limits for each timeframe or occurrence

*This model accepts additional fields of type Object.*

## Structure

`TimeAndOccurrenceBasedTransferLimits`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `day` | [`TimeframeBasedLimitsForAPaymentNetwork5`](../../doc/models/timeframe-based-limits-for-a-payment-network-5.md) | Optional | The transfer limits for the current day |
| `week` | [`TimeframeBasedLimitsForAPaymentNetwork1`](../../doc/models/timeframe-based-limits-for-a-payment-network-1.md) | Optional | The transfer limits for the current week |
| `month` | [`TimeframeBasedLimitsForAPaymentNetwork2`](../../doc/models/timeframe-based-limits-for-a-payment-network-2.md) | Optional | The transfer limits for the current month |
| `year` | [`TimeframeBasedLimitsForAPaymentNetwork3`](../../doc/models/timeframe-based-limits-for-a-payment-network-3.md) | Optional | The transfer limits for the current year |
| `transaction` | [`OccurrenceBasedLimitsForAPaymentNetwork2`](../../doc/models/occurrence-based-limits-for-a-payment-network-2.md) | Optional | The transfer limits taking effect from all the timeframe limits |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
time_and_occurrence_based_transfer_limits = TimeAndOccurrenceBasedTransferLimits.new(
  day: TimeframeBasedLimitsForAPaymentNetwork5.new(
    resets_on: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
    transfer_max_amount: 108.3,
    transfer_remaining_amount: 199.76,
    max_occurrence: 168,
    remaining_occurrence: 46,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  week: TimeframeBasedLimitsForAPaymentNetwork1.new(
    resets_on: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
    transfer_max_amount: 238.72,
    transfer_remaining_amount: 74.18,
    max_occurrence: 102,
    remaining_occurrence: 32,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  month: TimeframeBasedLimitsForAPaymentNetwork2.new(
    resets_on: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
    transfer_max_amount: 46.02,
    transfer_remaining_amount: 137.48,
    max_occurrence: 172,
    remaining_occurrence: 218,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  year: TimeframeBasedLimitsForAPaymentNetwork3.new(
    resets_on: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
    transfer_max_amount: 25.7,
    transfer_remaining_amount: 117.16,
    max_occurrence: 156,
    remaining_occurrence: 234,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  transaction: OccurrenceBasedLimitsForAPaymentNetwork2.new(
    transfer_max_amount: 238.5,
    transfer_remaining_amount: 73.96,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

