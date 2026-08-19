
# Availability List Entity

Response object for /availability API

*This model accepts additional fields of type Object.*

## Structure

`AvailabilityListEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `availability` | [`Array[AvailabilityEntity]`](../../doc/models/availability-entity.md) | Optional | Zero or more API availability metrics |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
availability_list_entity = AvailabilityListEntity.new(
  availability: [
    AvailabilityEntity.new(
      status: AvailabilityStatus3::ALIVE,
      description: 'description0',
      operation_id: FdxResourceOperationId3::CREATEPAYMENTINITIATIONPARTY,
      planned_availability: [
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
    ),
    AvailabilityEntity.new(
      status: AvailabilityStatus3::ALIVE,
      description: 'description0',
      operation_id: FdxResourceOperationId3::CREATEPAYMENTINITIATIONPARTY,
      planned_availability: [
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
    ),
    AvailabilityEntity.new(
      status: AvailabilityStatus3::ALIVE,
      description: 'description0',
      operation_id: FdxResourceOperationId3::CREATEPAYMENTINITIATIONPARTY,
      planned_availability: [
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
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

