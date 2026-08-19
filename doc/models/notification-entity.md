
# Notification Entity

Provides the base fields of a notification. Clients will read the EventType in `type` property to determine the expected notification payload

*This model accepts additional fields of type Object.*

## Structure

`NotificationEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `notification_id` | `String` | Required | Id of notification<br><br>**Constraints**: *Maximum Length*: `256` |
| `type` | [`EventType`](../../doc/models/event-type.md) | Required | The type of the event which the notification is about |
| `subtype` | `String` | Optional | An optional initiator-defined event subtype code or description if the event type needs to be further categorized or described. |
| `sent_on` | `DateTime` | Required | Time notification was sent |
| `category` | [`NotificationCategory1`](../../doc/models/notification-category-1.md) | Required | Category of notification |
| `severity` | [`NotificationSeverity2`](../../doc/models/notification-severity-2.md) | Optional | Notification severity |
| `priority` | [`NotificationPriority2`](../../doc/models/notification-priority-2.md) | Optional | Notification priority |
| `publisher` | [`PartyEntity1`](../../doc/models/party-entity-1.md) | Required | Publisher of notification |
| `subscriber` | [`PartyEntity2`](../../doc/models/party-entity-2.md) | Optional | Subscriber to this notification |
| `notification_payload` | [`NotificationPayloadEntity2`](../../doc/models/notification-payload-entity-2.md) | Required | Notification-specific key-value paired data |
| `url` | [`HateoasLink3`](../../doc/models/hateoas-link-3.md) | Optional | URL to retrieve further details related to notification |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
notification_entity = NotificationEntity.new(
  notification_id: 'notificationId8',
  type: EventType::PLANNED_OUTAGE,
  sent_on: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  category: NotificationCategory1::SECURITY,
  publisher: PartyEntity1.new(
    name: 'name2',
    type: PartyType3::DATA_RECIPIENT,
    home_uri: 'homeUri6',
    logo_uri: 'logoUri0',
    registry: Registry3::ICANN,
    registered_entity_name: 'registeredEntityName0',
    registered_entity_id: 'registeredEntityId8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  notification_payload: NotificationPayloadEntity2.new(
    id: 'id0',
    id_type: NotificationPayloadIdType2::MAINTENANCE,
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
      )
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  subtype: 'subtype4',
  severity: NotificationSeverity2::WARNING,
  priority: NotificationPriority2::LOW,
  subscriber: PartyEntity2.new(
    name: 'name0',
    type: PartyType3::DATA_ACCESS_PLATFORM,
    home_uri: 'homeUri4',
    logo_uri: 'logoUri8',
    registry: Registry3::FDX,
    registered_entity_name: 'registeredEntityName8',
    registered_entity_id: 'registeredEntityId0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  url: HateoasLink3.new(
    href: 'href6',
    action: HttpActionType2::POST,
    rel: 'rel0',
    types: [
      ContentTypes::ENUM_APPLICATIONJWT,
      ContentTypes::ENUM_APPLICATIONPDF,
      ContentTypes::ENUM_APPLICATIONZIP
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

