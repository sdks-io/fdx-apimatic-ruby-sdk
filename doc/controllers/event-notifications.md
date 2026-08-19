# Event Notifications

```ruby
event_notifications_controller = client.event_notifications
```

## Class Name

`EventNotificationsController`

## Methods

* [Create Notification Subscription](../../doc/controllers/event-notifications.md#create-notification-subscription)
* [Get Notification Subscription](../../doc/controllers/event-notifications.md#get-notification-subscription)
* [Delete Notification Subscription](../../doc/controllers/event-notifications.md#delete-notification-subscription)
* [Publish Notification](../../doc/controllers/event-notifications.md#publish-notification)
* [Get Notifications](../../doc/controllers/event-notifications.md#get-notifications)


# Create Notification Subscription

Creates notification subscription entry on the server

```ruby
def create_notification_subscription(x_fapi_interaction_id,
                                     fdx_api_actor_type: nil,
                                     fdx_api_data_provider_id: nil,
                                     body: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `body` | [`NotificationSubscriptionEntity`](../../doc/models/notification-subscription-entity.md) | Body, Optional | Notification subscription |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`NotificationSubscriptionEntity`](../../doc/models/notification-subscription-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

body = NotificationSubscriptionEntity.new(
  type: EventType1::CONSENT_REVOKED,
  category: NotificationCategory1::CONSENT,
  callback_url: 'https://abc.com/notification',
  subscriber: PartyEntity3.new(
    name: 'ABC Inc',
    type: PartyType3::DATA_ACCESS_PLATFORM,
    home_uri: 'https://abc.com/logo',
    logo_uri: 'https://abc.com/logo',
    registry: Registry3::FDX,
    registered_entity_name: 'ABC',
    registered_entity_id: 'ABC123'
  ),
  effective_date: Date.iso8601('2021-11-24'),
  subscription_id: 'GUID-SubscriptionId1'
)

result = event_notifications_controller.create_notification_subscription(
  x_fapi_interaction_id,
  body: body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "type": "CONSENT_REVOKED",
  "category": "CONSENT",
  "callbackUrl": "https://abc.com/notification",
  "subscriber": {
    "name": "ABC Inc",
    "type": "DATA_ACCESS_PLATFORM",
    "homeUri": "https://abc.com/logo",
    "logoUri": "https://abc.com/logo",
    "registry": "FDX",
    "registeredEntityName": "ABC",
    "registeredEntityId": "ABC123"
  },
  "effectiveDate": "2021-11-24",
  "subscriptionId": "GUID-SubscriptionId2"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Input sent by client does not satisfy API specification | [`ErrorException`](../../doc/models/error-exception.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`ErrorException`](../../doc/models/error-exception.md) |
| 405 | Method Not Allowed | [`ErrorException`](../../doc/models/error-exception.md) |
| 429 | Too Many Requests | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Notification Subscription

Call to get notification subscription

```ruby
def get_notification_subscription(x_fapi_interaction_id,
                                  subscription_id,
                                  fdx_api_actor_type: nil,
                                  fdx_api_data_provider_id: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `subscription_id` | `String` | Template, Required | ID of notification subscription<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`NotificationSubscriptionEntity`](../../doc/models/notification-subscription-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

subscription_id = 'subscriptionId0'

fdx_api_actor_type = FdxApiActorType::BATCH

result = event_notifications_controller.get_notification_subscription(
  x_fapi_interaction_id,
  subscription_id,
  fdx_api_actor_type: fdx_api_actor_type
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "type": "CONSENT_REVOKED",
  "category": "CONSENT",
  "callbackUrl": "https://abc.com/notification",
  "subscriber": {
    "name": "ABC Inc",
    "type": "DATA_ACCESS_PLATFORM",
    "homeUri": "https://abc.com/logo",
    "logoUri": "https://abc.com/logo",
    "registry": "FDX",
    "registeredEntityName": "ABC",
    "registeredEntityId": "ABC123"
  },
  "effectiveDate": "2021-11-24",
  "subscriptionId": "GUID-SubscriptionId2"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Input sent by client does not satisfy API specification | [`ErrorException`](../../doc/models/error-exception.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`ErrorException`](../../doc/models/error-exception.md) |
| 405 | Method Not Allowed | [`ErrorException`](../../doc/models/error-exception.md) |
| 429 | Too Many Requests | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Delete Notification Subscription

Delete a notification subscription

```ruby
def delete_notification_subscription(x_fapi_interaction_id,
                                     subscription_id,
                                     fdx_api_actor_type: nil,
                                     fdx_api_data_provider_id: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `subscription_id` | `String` | Template, Required | ID of notification subscription<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**204**: No Content

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

subscription_id = 'subscriptionId0'

fdx_api_actor_type = FdxApiActorType::BATCH

result = event_notifications_controller.delete_notification_subscription(
  x_fapi_interaction_id,
  subscription_id,
  fdx_api_actor_type: fdx_api_actor_type
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ErrorException`](../../doc/models/error-exception.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`ErrorException`](../../doc/models/error-exception.md) |
| 405 | Method Not Allowed | [`ErrorException`](../../doc/models/error-exception.md) |
| 429 | Too Many Requests | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Publish Notification

Publish Notification

```ruby
def publish_notification(x_fapi_interaction_id,
                         fdx_api_actor_type: nil,
                         fdx_api_data_provider_id: nil,
                         body: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `body` | [`NotificationEntity`](../../doc/models/notification-entity.md) | Body, Optional | - |

## Response Type

**204**: No Content

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

body = NotificationEntity.new(
  notification_id: 'req123456-GUID',
  type: EventType::CONSENT_REVOKED,
  sent_on: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  category: NotificationCategory1::SECURITY,
  publisher: PartyEntity1.new(
    name: 'XYZ Inc',
    type: PartyType3::DATA_ACCESS_PLATFORM,
    home_uri: 'http://example.com',
    logo_uri: 'http://example.com',
    registry: Registry3::FDX,
    registered_entity_name: 'XYZ',
    registered_entity_id: 'xyz1234'
  ),
  notification_payload: NotificationPayloadEntity2.new(
    id: 'ConsentID-1',
    id_type: NotificationPayloadIdType2::CONSENT,
    attributes: [
      FiAttributeEntity.new(
        name: 'INITIATOR',
        value: 'INDIVIDUAL'
      ),
      FiAttributeEntity.new(
        name: 'REASON',
        value: 'USER_ACTION'
      )
    ]
  ),
  severity: NotificationSeverity2::EMERGENCY,
  priority: NotificationPriority2::HIGH,
  subscriber: PartyEntity2.new(
    name: 'ABC Inc',
    type: PartyType3::DATA_ACCESS_PLATFORM,
    home_uri: 'http://example.com',
    logo_uri: 'http://example.com',
    registry: Registry3::FDX,
    registered_entity_name: 'ABC',
    registered_entity_id: 'ABC123'
  ),
  url: HateoasLink3.new(
    href: 'https://api.xyz.com/fdx/v6/consents/ConsentID-1/revocation',
    action: HttpActionType2::GET,
    rel: 'consent',
    types: [
      ContentTypes::ENUM_APPLICATIONJSON
    ]
  )
)

result = event_notifications_controller.publish_notification(
  x_fapi_interaction_id,
  body: body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 405 | Method Not Allowed | [`ErrorException`](../../doc/models/error-exception.md) |
| 429 | Too Many Requests | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Notifications

Get Notifications

```ruby
def get_notifications(x_fapi_interaction_id,
                      fdx_api_actor_type: nil,
                      fdx_api_data_provider_id: nil,
                      limit: nil,
                      page_key: nil,
                      offset: nil,
                      fdx_api_data_recipient_id: nil,
                      data_recipient_id: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `limit` | `Integer` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |
| `page_key` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Pagination can be implemented per provider's preference |
| `offset` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Deprecated in favor of PageKeyQuery, will be removed with a future major release |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `data_recipient_id` | `String` | Query, Optional | ID of Data Recipient (DR), omit for all DRs of a Data Access Platform. Deprecated in v6.5 and replaced with new shared parameter `FdxApiDataRecipientIdHeader`<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`NotificationsEntity`](../../doc/models/notifications-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = event_notifications_controller.get_notifications(
  x_fapi_interaction_id,
  fdx_api_actor_type: fdx_api_actor_type,
  fdx_api_data_recipient_id: fdx_api_data_recipient_id
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "notifications": [
    {
      "notificationId": "0a318518-ca16-4e66-1234",
      "type": "RISK",
      "sentOn": "2021-07-15T14:46:41.375Z",
      "category": "FRAUD",
      "severity": "EMERGENCY",
      "priority": "HIGH",
      "publisher": {
        "name": "XYZ Inc",
        "type": "DATA_ACCESS_PLATFORM",
        "homeUri": "http://example.com",
        "logoUri": "http://example.com",
        "registry": "FDX",
        "registeredEntityName": "XYZ",
        "registeredEntityId": "xyz1234"
      },
      "subscriber": {
        "name": "ABC Inc",
        "type": "DATA_ACCESS_PLATFORM",
        "homeUri": "http://example.com",
        "logoUri": "http://example.com",
        "registry": "FDX",
        "registeredEntityName": "ABC",
        "registeredEntityId": "ABC123"
      },
      "notificationPayload": {
        "id": "0a318518-ca16-4e66-be76-865a632ea771",
        "idType": "ACCOUNT"
      },
      "url": {
        "href": "https://api.xyz.com/fdx/v4/notifications?dataRecipientId=FIREFLY",
        "action": "GET",
        "rel": "notification",
        "types": [
          "application/json"
        ]
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 405 | Method Not Allowed | [`ErrorException`](../../doc/models/error-exception.md) |
| 429 | Too Many Requests | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

