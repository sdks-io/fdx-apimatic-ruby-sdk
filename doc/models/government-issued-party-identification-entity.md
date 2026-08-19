
# Government Issued Party Identification Entity

Government issued identification document that is used to uniquely
identify a person or business

*This model accepts additional fields of type Object.*

## Structure

`GovernmentIssuedPartyIdentificationEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id_number` | `String` | Optional | Identification number<br><br>**Constraints**: *Maximum Length*: `256` |
| `issued_date` | `String` | Optional | Issued date |
| `expiry_date` | `String` | Optional | Expiry date |
| `type` | [`GovernmentIssuedIdType2`](../../doc/models/government-issued-id-type-2.md) | Optional | Type of the identification |
| `issuing_country_name` | `String` | Optional | Name of the issuing country |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
government_issued_party_identification_entity = GovernmentIssuedPartyIdentificationEntity.new(
  id_number: 'idNumber0',
  issued_date: 'issuedDate6',
  expiry_date: 'expiryDate2',
  type: GovernmentIssuedIdType2::DRIVERLICENSE,
  issuing_country_name: 'issuingCountryName2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

