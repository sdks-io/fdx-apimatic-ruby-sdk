
# Commercial Code Entity

The code for a specific treasury management defined field.
The [X9 BTRS/BTR3 standard](https://x9.org/standards/btrs/) (formerly named BAI2) for corporate and treasury data elements is proposed to provide the basis of (or starting point for) representing summary, account, and transaction codes for the Corp/Treasury Entity, subject to any necessary modifications useful to the members of the FDX consortium and users of the API specification

*This model accepts additional fields of type Object.*

## Structure

`CommercialCodeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`TreasuryManagementType`](../../doc/models/treasury-management-type.md) | Optional | The source of Treasury Management account definition; one of BAI, BTRS, ISO, SWIFT |
| `code` | `String` | Optional | The code of the Treasury Management defined field |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
commercial_code_entity = CommercialCodeEntity.new(
  type: TreasuryManagementType::ISO,
  code: 'code2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

