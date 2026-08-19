
# Suspected Fraud Incident Entity

Notification of suspected fraud

*This model accepts additional fields of type Object.*

## Structure

`SuspectedFraudIncidentEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | Extensible string enum identifying the type of suspected fraud. Initially this will always be set to "ACCOUNT_TAKEOVER". Additional values may be defined in the future<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `256` |
| `suspected_incident_id` | `String` | Optional | Unique identifier for the suspected fraud incident<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `256` |
| `reason` | `String` | Optional | Free text justification for suspecting fraud<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `256` |
| `fi_attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | Array of financial institution-specific attributes. Can be used to provide additional structured context on the suspected fraud for the FI to use in determining a resolution |
| `reporter` | [`PartyEntity4`](../../doc/models/party-entity-4.md) | Optional | Identity of the party responsible for identifying and reporting the suspected fraud. This might be the DP, DAP, a vendor, a payment network, or other entity |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
suspected_fraud_incident_entity = SuspectedFraudIncidentEntity.new(
  type: 'ACCOUNT_TAKEOVER',
  suspected_incident_id: '0a318518-ca16-4e66-be76-865a632ea771',
  reason: 'User-submitted identity data did not match account',
  fi_attributes: [
    FiAttributeEntity.new(
      name: 'name6',
      value: 'value8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    FiAttributeEntity.new(
      name: 'name6',
      value: 'value8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  reporter: PartyEntity4.new(
    name: 'name2',
    type: PartyType3::MERCHANT,
    home_uri: 'homeUri6',
    logo_uri: 'logoUri0',
    registry: Registry3::ICANN,
    registered_entity_name: 'registeredEntityName0',
    registered_entity_id: 'registeredEntityId8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

