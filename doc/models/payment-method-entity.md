
# Payment Method Entity

A method of payment, also known as a payment type or payment rail

*This model accepts additional fields of type Object.*

## Structure

`PaymentMethodEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_method_id` | `String` | Optional | Unique identifier of the payment method |
| `external_local_instrument_1_code` | `String` | Optional | Unique identifier code of the payment method rail as documented<br>internally to the FI. This is aligned with ISO 20022 pain.001,<br>transaction level |
| `external_clearing_system_identification_1_code` | `String` | Optional | Unique identifier code of the external clearing system.<br>This is aligned with ISO 20022 pacs.008 group level. It can be<br>used to send the payment rail for the payment. ISO has already<br>listed codes in the fields which indicates the payment rail like<br>"ACH" for ACH, "ACS" for EFT Payments, "LVT" for Canada LVTS,<br>"LYX" for Lynx Canada, etc. |
| `external_clearing_system_identification_1_proprietary` | `String` | Optional | For few examples where the payment rail is not part of the ISO 20022 scope |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_method_entity = PaymentMethodEntity.new(
  payment_method_id: 'paymentMethodId0',
  external_local_instrument1_code: 'externalLocalInstrument1Code6',
  external_clearing_system_identification1_code: 'externalClearingSystemIdentification1Code0',
  external_clearing_system_identification1_proprietary: 'externalClearingSystemIdentification1Proprietary6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

