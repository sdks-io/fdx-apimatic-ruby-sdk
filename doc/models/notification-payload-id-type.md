
# Notification Payload Id Type

Type of entity causing origination of a notification

*This model accepts additional fields of type Object.*

## Enumeration

`NotificationPayloadIdType`

## Fields

| Name |
|  --- |
| `ACCOUNT` |
| `CONSENT` |
| `CUSTOMER` |
| `MAINTENANCE` |
| `PARTY` |
| `PAYMENT_NETWORK` |
| `TOKENIZED_ACCOUNT_NUMBER` |

## Example

```ruby
notification_payload_id_type = NotificationPayloadIdType::PAYMENT_NETWORK
```

