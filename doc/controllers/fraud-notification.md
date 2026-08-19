# Fraud Notification

```ruby
fraud_notification_controller = client.fraud_notification
```

## Class Name

`FraudNotificationController`


# Report Suspected Fraud Incident

**This endpoint is deprecated.**

Deprecated by RFC 0409 for v6.5 - Instead use event-notifications endpoint /notifications to notify data provider, data access platform or data recipient of suspected fraud

```ruby
def report_suspected_fraud_incident(x_fapi_interaction_id,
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
| `body` | [`SuspectedFraudIncidentEntity`](../../doc/models/suspected-fraud-incident-entity.md) | Body, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

body = SuspectedFraudIncidentEntity.new(
  type: 'RISK',
  suspected_incident_id: '0a318518-ca16-4e66-be76-865a632ea771',
  reporter: PartyEntity4.new(
    name: 'ABC Inc',
    type: PartyType3::DATA_ACCESS_PLATFORM,
    home_uri: 'http://example.com',
    logo_uri: 'http://example.com',
    registry: Registry3::FDX,
    registered_entity_name: 'ABC',
    registered_entity_id: 'ABC123'
  )
)

result = fraud_notification_controller.report_suspected_fraud_incident(
  x_fapi_interaction_id,
  body: body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

