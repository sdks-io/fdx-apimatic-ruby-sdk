
# Revocation Request Entity

Details of request to revoke consent

*This model accepts additional fields of type Object.*

## Structure

`RevocationRequestEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reason` | [`UpdateReason2`](../../doc/models/update-reason-2.md) | Optional | The reason for the revocation or status change, one of `BUSINESS_RULE`, `SECURITY_EVENT`, `USER_ACTION` or `OTHER` |
| `other_reason` | `String` | Optional | Text description of an `OTHER` reason |
| `initiator` | [`PartyType2`](../../doc/models/party-type-2.md) | Optional | The party initiating revocation |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
revocation_request_entity = RevocationRequestEntity.new(
  reason: UpdateReason2::SECURITY_EVENT,
  other_reason: 'otherReason6',
  initiator: PartyType2::DATA_RECIPIENT,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

