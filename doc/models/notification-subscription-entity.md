
# Notification Subscription Entity

Provides the fields of a notification subscription

*This model accepts additional fields of type Object.*

## Structure

`NotificationSubscriptionEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`EventType1`](../../doc/models/event-type-1.md) | Required | Type of notification |
| `category` | [`NotificationCategory1`](../../doc/models/notification-category-1.md) | Required | Category of notification |
| `callback_url` | `String` | Required | Callback URL. Previous callback URL will be updated with latest. |
| `subscriber` | [`PartyEntity3`](../../doc/models/party-entity-3.md) | Required | The Party who is subscribing to the notification |
| `effective_date` | `Date` | Optional | Effective date of notification |
| `subscription_id` | `String` | Optional | Subscription id of notification<br><br>**Constraints**: *Maximum Length*: `256` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
notification_subscription_entity = NotificationSubscriptionEntity.new(
  type: EventType1::TAN_ACTIVATED,
  category: NotificationCategory1::SECURITY,
  callback_url: 'callbackUrl4',
  subscriber: PartyEntity3.new(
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
  effective_date: Date.iso8601('2021-07-15'),
  subscription_id: 'subscriptionId0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

