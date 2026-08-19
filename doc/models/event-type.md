
# Event Type

The type of the event which the notification is about

*This model accepts additional fields of type Object.*

## Enumeration

`EventType`

## Fields

| Name |
|  --- |
| `ACCOUNT_TAKEOVER` |
| `ADDRESS_CHANGED` |
| `BALANCE` |
| `CONSENT_EXPIRED` |
| `CONSENT_GRANTED` |
| `CONSENT_REVOKED` |
| `CONSENT_UPDATED` |
| `CUSTOM` |
| `MFA_TARGET_CHANGED` |
| `PHONE_CHANGED` |
| `PLANNED_OUTAGE` |
| `RISK` |
| `SERVICE` |
| `SUSPECTED_INCIDENT` |
| `TAN_ACTIVATED` |
| `TAN_CREATED` |
| `TAN_REVOKED` |
| `TAN_SUSPENDED` |

## Example

```ruby
event_type = EventType::CONSENT_GRANTED
```

