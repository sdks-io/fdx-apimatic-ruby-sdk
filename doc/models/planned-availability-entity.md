
# Planned Availability Entity

Provider's plan for API availability

*This model accepts additional fields of type Object.*

## Structure

`PlannedAvailabilityEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`AvailabilityStatus1`](../../doc/models/availability-status-1.md) | Optional | API availability status for this time period |
| `description` | `String` | Optional | Description of API availability status |
| `start_time` | `DateTime` | Optional | Start time for this status period |
| `end_time` | `DateTime` | Optional | End time for this status period |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
planned_availability_entity = PlannedAvailabilityEntity.new(
  status: AvailabilityStatus1::MAINTENANCE,
  description: 'description2',
  start_time: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  end_time: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

