
# Organization Name Entity

Logical grouping of name attributes that are particular to
an Organization type of payment initiation party.
Japanese participants should send 'Kana' values in name fields using the
character set defined by Zengin (Japanese Banks' Payment Clearing Network)

*This model accepts additional fields of type Object.*

## Structure

`OrganizationNameEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `company_name` | `String` | Optional | Name value of the organization |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
organization_name_entity = OrganizationNameEntity.new(
  company_name: 'companyName6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

