
# Generic Account Identification Entity

Generic account identifier entity

*This model accepts additional fields of type Object.*

## Structure

`GenericAccountIdentificationEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | Account identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `issuer_name` | `String` | Optional | Name of the issuer |
| `id_scheme` | [External Account Id Scheme entity](../../doc/models/external-account-id-scheme-entity.md) \| [Proprietary Account Id Scheme entity](../../doc/models/proprietary-account-id-scheme-entity.md) \| nil | Optional | This is a container for one-of cases. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
generic_account_identification_entity = GenericAccountIdentificationEntity.new(
  account_id: 'accountId2',
  issuer_name: 'issuerName0',
  id_scheme: ExternalAccountIdSchemeEntity.new(
    id_code: 'idCode2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

