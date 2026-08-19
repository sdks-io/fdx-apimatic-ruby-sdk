
# Payment Initiation Party Summary Entity

Summary of a payment initiation party

*This model accepts additional fields of type Object.*

## Structure

`PaymentInitiationPartySummaryEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_initiation_party_id` | `String` | Optional | Unique identifier of a payment initiation party |
| `name` | [`PaymentInitiationPartyNameEntity3`](../../doc/models/payment-initiation-party-name-entity-3.md) | Optional | Details of the name |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_initiation_party_summary_entity = PaymentInitiationPartySummaryEntity.new(
  payment_initiation_party_id: 'paymentInitiationPartyId2',
  name: PaymentInitiationPartyNameEntity3.new(
    alias_name: 'aliasName2',
    detail: OrganizationNameEntity.new(
      company_name: 'companyName0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

