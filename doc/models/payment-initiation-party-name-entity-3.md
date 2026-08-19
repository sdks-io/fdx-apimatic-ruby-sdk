
# Payment Initiation Party Name Entity 3

Details of the name

*This model accepts additional fields of type Object.*

## Structure

`PaymentInitiationPartyNameEntity3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `alias_name` | `String` | Optional | Alias name |
| `detail` | [Organization Name entity](../../doc/models/organization-name-entity.md) \| [Individual name](../../doc/models/individual-name.md) \| nil | Optional | This is a container for one-of cases. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_initiation_party_name_entity3 = PaymentInitiationPartyNameEntity3.new(
  alias_name: 'aliasName4',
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

