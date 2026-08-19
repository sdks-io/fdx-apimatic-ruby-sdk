
# Payment Initiation Party Name Entity 1

Name entity associated with the payment initiation party

*This model accepts additional fields of type Object.*

## Structure

`PaymentInitiationPartyNameEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `alias_name` | `String` | Optional | Alias name |
| `detail` | [Organization Name entity](../../doc/models/organization-name-entity.md) \| [Individual name](../../doc/models/individual-name.md) \| nil | Optional | This is a container for one-of cases. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_initiation_party_name_entity1 = PaymentInitiationPartyNameEntity1.new(
  alias_name: 'aliasName8',
  detail: OrganizationNameEntity.new(
    company_name: 'companyName0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

