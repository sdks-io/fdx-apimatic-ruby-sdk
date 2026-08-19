
# Consent Revocations Entity

Array of consent grant revocation requests

*This model accepts additional fields of type Object.*

## Structure

`ConsentRevocationsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `revocations` | [`Array[ConsentRevocationEntity]`](../../doc/models/consent-revocation-entity.md) | Optional | Array of revocation requests |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
consent_revocations_entity = ConsentRevocationsEntity.new(
  revocations: [
    ConsentRevocationEntity.new(
      status: EventStatus2::ACTIVE,
      reason: UpdateReason2::BUSINESS_RULE,
      other_reason: 'otherReason2',
      initiator: PartyType4::INDIVIDUAL,
      updated_time: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    ConsentRevocationEntity.new(
      status: EventStatus2::ACTIVE,
      reason: UpdateReason2::BUSINESS_RULE,
      other_reason: 'otherReason2',
      initiator: PartyType4::INDIVIDUAL,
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

