
# Notification Payload Entity

The payload data of event for which notification is being sent

*This model accepts additional fields of type Object.*

## Structure

`NotificationPayloadEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | ID for the origination entity related to the notification<br><br>**Constraints**: *Maximum Length*: `256` |
| `id_type` | [`NotificationPayloadIdType2`](../../doc/models/notification-payload-id-type-2.md) | Optional | Type of entity causing origination of the notification with the given ID |
| `event` | [`LifecycleEventEntity1`](../../doc/models/lifecycle-event-entity-1.md) | Optional | Reason and initiator of change event reported in this notification |
| `custom_fields` | [`FiAttributeEntity1`](../../doc/models/fi-attribute-entity-1.md) | Optional | A single custom key-value pair for a notification. Deprecated in release v6.6 and replaced with `attributes` array |
| `attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | Array of custom key-value pairs for a notification |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
notification_payload_entity = NotificationPayloadEntity.new(
  id: 'id4',
  id_type: NotificationPayloadIdType2::PAYMENT_NETWORK,
  event: LifecycleEventEntity1.new(
    status: EventStatus2::REVOKED,
    reason: UpdateReason2::SECURITY_EVENT,
    other_reason: 'otherReason2',
    initiator: PartyType4::VENDOR,
    updated_time: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  custom_fields: FiAttributeEntity1.new(
    name: 'name0',
    value: 'value2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  attributes: [
    FiAttributeEntity.new(
      name: 'name4',
      value: 'value6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    FiAttributeEntity.new(
      name: 'name4',
      value: 'value6',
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

