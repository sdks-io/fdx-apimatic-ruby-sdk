
# External Financial Institution Id Scheme Entity

External financial institution identification scheme

*This model accepts additional fields of type Object.*

## Structure

`ExternalFinancialInstitutionIdSchemeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id_code` | `String` | Optional | Identification code<br><br>**Constraints**: *Maximum Length*: `256` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
external_financial_institution_id_scheme_entity = ExternalFinancialInstitutionIdSchemeEntity.new(
  id_code: 'idCode4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

