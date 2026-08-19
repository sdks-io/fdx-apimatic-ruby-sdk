
# Consent Grants Entity

Array of customer Consent Grants

*This model accepts additional fields of type Object.*

## Structure

`ConsentGrantsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `consent_grants` | [`Array[ConsentGrantEntity]`](../../doc/models/consent-grant-entity.md) | Optional | The list of consent grants for the requested customer id |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
consent_grants_entity = ConsentGrantsEntity.new(
  consent_grants: [
    ConsentGrantEntity.new(
      customer_id: 'customerId0',
      parties: [
        PartyEntity.new(
          name: 'name2',
          type: PartyType3::DATA_PROVIDER,
          home_uri: 'homeUri4',
          logo_uri: 'logoUri0',
          registry: Registry3::FDX,
          registered_entity_name: 'registeredEntityName0',
          registered_entity_id: 'registeredEntityId8',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        PartyEntity.new(
          name: 'name2',
          type: PartyType3::DATA_PROVIDER,
          home_uri: 'homeUri4',
          logo_uri: 'logoUri0',
          registry: Registry3::FDX,
          registered_entity_name: 'registeredEntityName0',
          registered_entity_id: 'registeredEntityId8',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        PartyEntity.new(
          name: 'name2',
          type: PartyType3::DATA_PROVIDER,
          home_uri: 'homeUri4',
          logo_uri: 'logoUri0',
          registry: Registry3::FDX,
          registered_entity_name: 'registeredEntityName0',
          registered_entity_id: 'registeredEntityId8',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      duration_type: ConsentDurationType2::PERSISTENT,
      duration_period: 144,
      lookback_period: 146,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    ConsentGrantEntity.new(
      customer_id: 'customerId0',
      parties: [
        PartyEntity.new(
          name: 'name2',
          type: PartyType3::DATA_PROVIDER,
          home_uri: 'homeUri4',
          logo_uri: 'logoUri0',
          registry: Registry3::FDX,
          registered_entity_name: 'registeredEntityName0',
          registered_entity_id: 'registeredEntityId8',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        PartyEntity.new(
          name: 'name2',
          type: PartyType3::DATA_PROVIDER,
          home_uri: 'homeUri4',
          logo_uri: 'logoUri0',
          registry: Registry3::FDX,
          registered_entity_name: 'registeredEntityName0',
          registered_entity_id: 'registeredEntityId8',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        PartyEntity.new(
          name: 'name2',
          type: PartyType3::DATA_PROVIDER,
          home_uri: 'homeUri4',
          logo_uri: 'logoUri0',
          registry: Registry3::FDX,
          registered_entity_name: 'registeredEntityName0',
          registered_entity_id: 'registeredEntityId8',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      duration_type: ConsentDurationType2::PERSISTENT,
      duration_period: 144,
      lookback_period: 146,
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

