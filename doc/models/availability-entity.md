
# Availability Entity

Response object for /availability API

*This model accepts additional fields of type Object.*

## Structure

`AvailabilityEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`AvailabilityStatus3`](../../doc/models/availability-status-3.md) | Optional | Status of API availability |
| `description` | `String` | Optional | Description of availability status |
| `operation_id` | [`FdxResourceOperationId3`](../../doc/models/fdx-resource-operation-id-3.md) | Optional | Operation ID (e.g. name) for this Availability |
| `planned_availability` | [`Array[PlannedAvailabilityEntity]`](../../doc/models/planned-availability-entity.md) | Optional | Provider's plan for API availability |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
availability_entity = AvailabilityEntity.new(
  status: AvailabilityStatus3::ALIVE,
  description: 'description2',
  operation_id: FdxResourceOperationId3::SCHEDULERECURRINGPAYMENT,
  planned_availability: [
    PlannedAvailabilityEntity.new(
      status: AvailabilityStatus1::MAINTENANCE,
      description: 'description6',
      start_time: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      end_time: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PlannedAvailabilityEntity.new(
      status: AvailabilityStatus1::MAINTENANCE,
      description: 'description6',
      start_time: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      end_time: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PlannedAvailabilityEntity.new(
      status: AvailabilityStatus1::MAINTENANCE,
      description: 'description6',
      start_time: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      end_time: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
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

