
# Consent Grant Entity

Record of user consent

*This model accepts additional fields of type Object.*

## Structure

`ConsentGrantEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customer_id` | `String` | Optional | Long-term persistent identity of the customer. This identity must be unique to the owning institution.<br><br>**Constraints**: *Maximum Length*: `256` |
| `parties` | [`Array[PartyEntity]`](../../doc/models/party-entity.md) | Optional | The non-end user parties participating in the Consent Grant. May include multiple parties, but should reference a single Data Recipient |
| `duration_type` | [`ConsentDurationType2`](../../doc/models/consent-duration-type-2.md) | Optional | The type of duration of the consent |
| `duration_period` | `Integer` | Optional | The consent duration in days from day of original grant |
| `lookback_period` | `Integer` | Optional | Period, in days, for which historical data may be requested; measured from request time, not grant time |
| `resources` | [`Array[ConsentResourceEntity]`](../../doc/models/consent-resource-entity.md) | Optional | Details of requested or granted resources and data clusters |
| `account_selection_filters` | [`AccountSelectionFilters1`](../../doc/models/account-selection-filters-1.md) | Optional | Optional filters indicating which account constraints are eligible for, or required by, the Data Recipient for authorization |
| `id` | `String` | Optional | The persistent identifier of the consent<br><br>**Constraints**: *Maximum Length*: `256` |
| `status` | [`ConsentGrantStatus2`](../../doc/models/consent-grant-status-2.md) | Optional | The current status of the consent |
| `created_time` | `DateTime` | Optional | When the consent was initially granted |
| `expiration_time` | `DateTime` | Optional | When the consent grant will become expired |
| `updated_time` | `DateTime` | Optional | When the consent grant was updated |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | Links for related Consent Grant records |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
consent_grant_entity = ConsentGrantEntity.new(
  customer_id: 'customerId6',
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
    )
  ],
  duration_type: ConsentDurationType2::TIME_BOUND,
  duration_period: 22,
  lookback_period: 24,
  created_time: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  expiration_time: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  updated_time: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

