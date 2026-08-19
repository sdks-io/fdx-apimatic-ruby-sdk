
# Commercial Code Entity 1

The code for a specific treasury management defined field

*This model accepts additional fields of type Object.*

## Structure

`CommercialCodeEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`TreasuryManagementType`](../../doc/models/treasury-management-type.md) | Optional | The source of Treasury Management account definition; one of BAI, BTRS, ISO, SWIFT |
| `code` | `String` | Optional | The code of the Treasury Management defined field |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
commercial_code_entity1 = CommercialCodeEntity1.new(
  type: TreasuryManagementType::BAI,
  code: 'code0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

