
# Consent Revocation Entity

Details of request to revoke consent grant

*This model accepts additional fields of type Object.*

## Structure

`ConsentRevocationEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`EventStatus2`](../../doc/models/event-status-2.md) | Optional | The status after the event or change requested, one of `ACTIVE`, `SUSPENDED`, `EXPIRED` or `REVOKED`, depending on entity type |
| `reason` | [`UpdateReason2`](../../doc/models/update-reason-2.md) | Optional | The reason for the revocation or status change, one of `BUSINESS_RULE`, `SECURITY_EVENT`, `USER_ACTION` or `OTHER` |
| `other_reason` | `String` | Optional | Additional information or description of an `OTHER` reason |
| `initiator` | [`PartyType4`](../../doc/models/party-type-4.md) | Optional | The party initiating the revocation or status change |
| `updated_time` | `DateTime` | Optional | When the lifecycle event occurred |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
consent_revocation_entity = ConsentRevocationEntity.new(
  status: EventStatus2::REVOKED,
  reason: UpdateReason2::SECURITY_EVENT,
  other_reason: 'otherReason2',
  initiator: PartyType4::DATA_RECIPIENT,
  updated_time: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

