
# Party Entity 3

The Party who is subscribing to the notification

*This model accepts additional fields of type Object.*

## Structure

`PartyEntity3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Required | Human recognizable common name |
| `type` | [`PartyType3`](../../doc/models/party-type-3.md) | Required | Extensible string enum identifying the type of the party |
| `home_uri` | `String` | Optional | URI for party, where an end user could learn more about the company or application involved in the data sharing chain |
| `logo_uri` | `String` | Optional | URI for a logo asset to be displayed to the end user |
| `registry` | [`Registry3`](../../doc/models/registry-3.md) | Optional | The registry containing the party's registration with name and id: FDX, GLEIF, ICANN, PRIVATE |
| `registered_entity_name` | `String` | Optional | Registered name of party |
| `registered_entity_id` | `String` | Optional | Registered id of party |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
party_entity3 = PartyEntity3.new(
  name: 'name8',
  type: PartyType3::DATA_ACCESS_PLATFORM,
  home_uri: 'homeUri8',
  logo_uri: 'logoUri6',
  registry: Registry3::ICANN,
  registered_entity_name: 'registeredEntityName6',
  registered_entity_id: 'registeredEntityId2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

