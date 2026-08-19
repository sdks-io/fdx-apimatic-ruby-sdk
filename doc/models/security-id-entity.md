
# Security Id Entity

Unique identifier for a security

*This model accepts additional fields of type Object.*

## Structure

`SecurityIdEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Security identifier<br><br>**Constraints**: *Maximum Length*: `256` |
| `id_type` | [`SecurityIdType1`](../../doc/models/security-id-type-1.md) | Optional | CINS, CMC, CME, CUSIP, ISIN, ITSA, NASDAQ, SEDOL, SICC, VALOR, WKN |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
security_id_entity = SecurityIdEntity.new(
  id: 'id8',
  id_type: SecurityIdType1::NASDAQ,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

