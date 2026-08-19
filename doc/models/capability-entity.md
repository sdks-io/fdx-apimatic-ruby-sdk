
# Capability Entity

The response object for the API /capability request

*This model accepts additional fields of type Object.*

## Structure

`CapabilityEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fdx_versions` | [`Array[FdxVersion]`](../../doc/models/fdx-version.md) | Optional | The FDX schema versions supported by one or more operations |
| `allowed_connections` | `Integer` | Optional | The number of concurrent connections allowed for this client |
| `active_connections` | `Integer` | Optional | The current number of active connections for this client |
| `message_format` | [`MessageFormat2`](../../doc/models/message-format-2.md) | Optional | Defaults to JSON |
| `operations` | [`Array[OperationEntity]`](../../doc/models/operation-entity.md) | Optional | The FDX API endpoints supported |
| `jwks_url` | [`HateoasLink5`](../../doc/models/hateoas-link-5.md) | Optional | The URL to retrieve the JWKS public keys from the data provider, needed to enable payload level encryption above the TLS layer |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
capability_entity = CapabilityEntity.new(
  fdx_versions: [
    FdxVersion::ENUM_V41,
    FdxVersion::ENUM_V42,
    FdxVersion::ENUM_V45
  ],
  allowed_connections: 38,
  active_connections: 220,
  message_format: MessageFormat2::JSON,
  operations: [
    OperationEntity.new(
      id: FdxResourceOperationId1::SEARCHREWARDPROGRAMS,
      availability: AvailabilityEntity1.new(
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
      also_supported: [
        FdxResourceOperationId::SCHEDULEPAYMENT,
        FdxResourceOperationId::SCHEDULERECURRINGPAYMENT
      ],
      version: 'version8',
      fdx_versions: [
        FdxVersion::ENUM_V51,
        FdxVersion::ENUM_V510,
        FdxVersion::ENUM_V511
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    OperationEntity.new(
      id: FdxResourceOperationId1::SEARCHREWARDPROGRAMS,
      availability: AvailabilityEntity1.new(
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
      also_supported: [
        FdxResourceOperationId::SCHEDULEPAYMENT,
        FdxResourceOperationId::SCHEDULERECURRINGPAYMENT
      ],
      version: 'version8',
      fdx_versions: [
        FdxVersion::ENUM_V51,
        FdxVersion::ENUM_V510,
        FdxVersion::ENUM_V511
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

