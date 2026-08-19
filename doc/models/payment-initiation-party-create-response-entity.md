
# Payment Initiation Party Create Response Entity

Entity that stores FI payment initiation party details. Each payment
initiation party will have a separate entry per FI customer, e.g. we
might have multiple payment initiation parties that represent the same
physical person, nevertheless since they are registered for separate
customers then they will have separate entries.

*This model accepts additional fields of type Object.*

## Structure

`PaymentInitiationPartyCreateResponseEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_initiation_party_id` | `String` | Optional | Unique identifier of a payment initiation party<br><br>**Constraints**: *Maximum Length*: `256` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_initiation_party_create_response_entity = PaymentInitiationPartyCreateResponseEntity.new(
  payment_initiation_party_id: 'paymentInitiationPartyId6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

