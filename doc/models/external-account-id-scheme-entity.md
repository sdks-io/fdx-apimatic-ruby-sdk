
# External Account Id Scheme Entity

External account identification scheme

*This model accepts additional fields of type Object.*

## Structure

`ExternalAccountIdSchemeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id_code` | `String` | Optional | Identification code<br><br>**Constraints**: *Maximum Length*: `256` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
external_account_id_scheme_entity = ExternalAccountIdSchemeEntity.new(
  id_code: 'idCode0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

