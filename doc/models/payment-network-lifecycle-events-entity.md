
# Payment Network Lifecycle Events Entity

List of lifecycle change events on a payment network pair of `bankId` and account `identifier` identified by the `paymentNetworkId`

*This model accepts additional fields of type Object.*

## Structure

`PaymentNetworkLifecycleEventsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `events` | [`Array[PaymentNetworkLifecycleEventEntity]`](../../doc/models/payment-network-lifecycle-event-entity.md) | Optional | The list of payment network lifecycle events such as revocation requests |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_network_lifecycle_events_entity = PaymentNetworkLifecycleEventsEntity.new(
  events: [
    PaymentNetworkLifecycleEventEntity.new(
      status: EventStatus2::ACTIVE,
      reason: UpdateReason2::BUSINESS_RULE,
      other_reason: 'otherReason2',
      initiator: PartyType4::TOKEN_ISSUER,
      updated_time: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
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

