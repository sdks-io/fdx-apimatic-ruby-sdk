
# Certification Metrics Entity

Response object for /certification-metrics API

*This model accepts additional fields of type Object.*

## Structure

`CertificationMetricsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metrics` | [`Array[CertificationMetricEntity]`](../../doc/models/certification-metric-entity.md) | Optional | Zero or more certification performance metrics |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
certification_metrics_entity = CertificationMetricsEntity.new(
  metrics: [
    CertificationMetricEntity.new(
      report_start_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      report_end_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      metrics_name: 'metricsName2',
      operation_ids: [
        FdxResourceOperationId::UPDATEACCOUNTTRANSFER,
        FdxResourceOperationId::SEARCHFORTRANSFERS,
        FdxResourceOperationId::SEARCHFORREQUESTFORPAYMENTS
      ],
      response_time_average: 109.04,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    CertificationMetricEntity.new(
      report_start_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      report_end_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      metrics_name: 'metricsName2',
      operation_ids: [
        FdxResourceOperationId::UPDATEACCOUNTTRANSFER,
        FdxResourceOperationId::SEARCHFORTRANSFERS,
        FdxResourceOperationId::SEARCHFORREQUESTFORPAYMENTS
      ],
      response_time_average: 109.04,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    CertificationMetricEntity.new(
      report_start_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      report_end_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      metrics_name: 'metricsName2',
      operation_ids: [
        FdxResourceOperationId::UPDATEACCOUNTTRANSFER,
        FdxResourceOperationId::SEARCHFORTRANSFERS,
        FdxResourceOperationId::SEARCHFORREQUESTFORPAYMENTS
      ],
      response_time_average: 109.04,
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

