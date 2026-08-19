
# Party Group Entity

Entity that allows payment initiation parties to be grouped using
specific business rules. Each payment initiation party can belong to
many groups.

*This model accepts additional fields of type Object.*

## Structure

`PartyGroupEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `group_id` | `String` | Optional | Unique identifier of a group of payment initiation parties<br><br>**Constraints**: *Maximum Length*: `256` |
| `name` | `String` | Optional | Associated name with the group of payment initiation parties |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
party_group_entity = PartyGroupEntity.new(
  group_id: 'groupId4',
  name: 'name8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

