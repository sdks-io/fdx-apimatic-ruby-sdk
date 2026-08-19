
# Payment Method System Proprietary

Proprietary identifier of the external clearing system when the payment rail is not part of the ISO 20022 scope

*This model accepts additional fields of type Object.*

## Structure

`PaymentMethodSystemProprietary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `external_clearing_system_identification_1_proprietary` | `String` | Optional | For few examples where the payment rail is not part of the ISO 20022 scope |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_method_system_proprietary = PaymentMethodSystemProprietary.new(
  external_clearing_system_identification1_proprietary: 'externalClearingSystemIdentification1Proprietary8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

