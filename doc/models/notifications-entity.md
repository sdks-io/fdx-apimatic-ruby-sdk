
# Notifications Entity

A paginated array of Notifications

*This model accepts additional fields of type Object.*

## Structure

`NotificationsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Page keys for navigating result sets |
| `links` | [`PageMetadataLinks1`](../../doc/models/page-metadata-links-1.md) | Optional | Resource URLs for navigating result sets |
| `notifications` | [`Array[NotificationEntity]`](../../doc/models/notification-entity.md) | Optional | An array of Notifications |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
notifications_entity = NotificationsEntity.new(
  page: PageMetadata.new(
    next_offset: 'nextOffset4',
    next_page_key: 'nextPageKey8',
    prev_offset: 'prevOffset0',
    previous_page_key: 'previousPageKey6',
    total_elements: 88,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  links: PageMetadataLinks1.new(
    mnext: HateoasLink1.new(
      href: 'href4',
      action: HttpActionType2::DELETE,
      rel: 'rel8',
      types: [
        ContentTypes::ENUM_APPLICATIONZIP
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    prev: HateoasLink2.new(
      href: 'href8',
      action: HttpActionType2::GET,
      rel: 'rel2',
      types: [
        ContentTypes::ENUM_APPLICATIONZIP
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  notifications: [
    NotificationEntity.new(
      notification_id: 'notificationId8',
      type: EventType::PLANNED_OUTAGE,
      sent_on: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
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
      priority: NotificationPriority2::MEDIUM,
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
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

