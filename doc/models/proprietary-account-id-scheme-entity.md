
# Proprietary Account Id Scheme Entity

Proprietary account identification scheme, as per ISO 20022 v1.

*This model accepts additional fields of type Object.*

## Structure

`ProprietaryAccountIdSchemeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `proprietary_name` | `String` | Optional | This property is related to the name of the identification scheme,<br>in the proprietary system, as per ISO 20022 v1. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
proprietary_account_id_scheme_entity = ProprietaryAccountIdSchemeEntity.new(
  proprietary_name: 'proprietaryName0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

