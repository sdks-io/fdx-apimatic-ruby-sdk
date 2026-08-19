
# Operation Entity

Definition of a supported API for the /capability response object

*This model accepts additional fields of type Object.*

## Structure

`OperationEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | [`FdxResourceOperationId1`](../../doc/models/fdx-resource-operation-id-1.md) | Optional | Operation ID (e.g. name) of this API |
| `availability` | [`AvailabilityEntity1`](../../doc/models/availability-entity-1.md) | Optional | Whether and how this API is currently supported |
| `also_supported` | [`Array[FdxResourceOperationId]`](../../doc/models/fdx-resource-operation-id.md) | Optional | Additional FDX API endpoints supported at this API, e.g. Transactions within Accounts, or TxImages within Transactions |
| `version` | `String` | Optional | Data provider's implementation version number for this operation, which is unrelated to the FDX API version |
| `fdx_versions` | [`Array[FdxVersion]`](../../doc/models/fdx-version.md) | Optional | FDX schema versions supported at this endpoint |
| `content_types` | [`Array[ContentTypes]`](../../doc/models/content-types.md) | Optional | HTTP response media types supported at this endpoint |
| `cut_off_time` | `DateTime` | Optional | Cut off time for same-day execution of activity request submitted to this API. Alternatively, the as-of time when EOD account balances are typically set |
| `link` | [`HateoasLink4`](../../doc/models/hateoas-link-4.md) | Optional | General HATEOAS link for this API, specifying supported action (GET, POST, etc) and contentTypes (application/json, image/png, etc), but without any path parameter values |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
operation_entity = OperationEntity.new(
  id: FdxResourceOperationId1::GETACCOUNTSTATEMENT,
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
    FdxResourceOperationId::GETPAYEE
  ],
  version: 'version2',
  fdx_versions: [
    FdxVersion::ENUM_V502,
    FdxVersion::ENUM_V503
  ],
  cut_off_time: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

