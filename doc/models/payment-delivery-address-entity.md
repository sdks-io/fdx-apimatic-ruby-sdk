
# Payment Delivery Address Entity

A single location for a party. A party (e.g. Branch) can have multiple registered
locations; street addresses, email addresses and/or telephone numbers

*This model accepts additional fields of type Object.*

## Structure

`PaymentDeliveryAddressEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`DeliveryAddressType2`](../../doc/models/delivery-address-type-2.md) | Optional | Type of delivery address |
| `address` | [Electronic Address entity](../../doc/models/electronic-address-entity.md) \| [Telephone Number](../../doc/models/telephone-number.md) \| [Address](../../doc/models/address.md) \| nil | Optional | This is a container for one-of cases. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_delivery_address_entity = PaymentDeliveryAddressEntity.new(
  type: DeliveryAddressType2::HOME,
  address: ElectronicAddressEntity.new(
    email_address_text: 'emailAddressText4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

