
# Payment Method Id

FI's unique identifier for the method of payment

*This model accepts additional fields of type Object.*

## Structure

`PaymentMethodId`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_method_id` | `String` | Optional | Unique identifier of the payment method |
| `external_local_instrument_1_code` | `String` | Optional | Unique identifier code of the payment method rail as documented<br>internally to the FI. This is aligned with ISO 20022 pain.001,<br>transaction level |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_method_id = PaymentMethodId.new(
  payment_method_id: 'paymentMethodId2',
  external_local_instrument1_code: 'externalLocalInstrument1Code8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

