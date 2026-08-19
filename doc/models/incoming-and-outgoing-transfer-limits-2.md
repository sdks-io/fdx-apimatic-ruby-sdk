
# Incoming and Outgoing Transfer Limits 2

The amount limits for transfers over this payment network

*This model accepts additional fields of type Object.*

## Structure

`IncomingAndOutgoingTransferLimits2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `out` | [`TimeAndOccurrenceBasedTransferLimits3`](../../doc/models/time-and-occurrence-based-transfer-limits-3.md) | Optional | Limits for outgoing transfers from the account |
| `min` | [`TimeAndOccurrenceBasedTransferLimits1`](../../doc/models/time-and-occurrence-based-transfer-limits-1.md) | Optional | Limits for incoming transfers to the account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
incoming_and_outgoing_transfer_limits2 = IncomingAndOutgoingTransferLimits2.new(
  out: TimeAndOccurrenceBasedTransferLimits3.new(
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
  ),
  min: TimeAndOccurrenceBasedTransferLimits1.new(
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
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

