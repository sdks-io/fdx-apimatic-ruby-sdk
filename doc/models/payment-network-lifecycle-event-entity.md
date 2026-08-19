
# Payment Network Lifecycle Event Entity

Details of a lifecycle change on a payment network pair of `bankId` and account `identifier` identified by the `paymentNetworkId` on a single account and payment network type

*This model accepts additional fields of type Object.*

## Structure

`PaymentNetworkLifecycleEventEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`EventStatus2`](../../doc/models/event-status-2.md) | Optional | The status after the event or change requested, one of `ACTIVE`, `SUSPENDED`, `EXPIRED` or `REVOKED`, depending on entity type |
| `reason` | [`UpdateReason2`](../../doc/models/update-reason-2.md) | Optional | The reason for the revocation or status change, one of `BUSINESS_RULE`, `SECURITY_EVENT`, `USER_ACTION` or `OTHER` |
| `other_reason` | `String` | Optional | Additional information or description of an `OTHER` reason |
| `initiator` | [`PartyType4`](../../doc/models/party-type-4.md) | Optional | The party initiating the revocation or status change |
| `updated_time` | `DateTime` | Optional | When the lifecycle event occurred |
| `payment_network_type` | [`PaymentNetworkType2`](../../doc/models/payment-network-type-2.md) | Optional | The payment network type for this event on this `paymentNetworkId` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_network_lifecycle_event_entity = PaymentNetworkLifecycleEventEntity.new(
  status: EventStatus2::ACTIVE,
  reason: UpdateReason2::BUSINESS_RULE,
  other_reason: 'otherReason6',
  initiator: PartyType4::TOKEN_ISSUER,
  updated_time: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

