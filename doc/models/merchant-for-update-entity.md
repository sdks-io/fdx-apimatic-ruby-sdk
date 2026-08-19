
# Merchant for Update Entity

Merchant's primary demographic information; name, location, contact phone. Japanese participants should send 'Kana' values in name fields using the character set defined by Zengin (Japanese Banks' Payment Clearing Network)

*This model accepts additional fields of type Object.*

## Structure

`MerchantForUpdateEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `display_name` | `String` | Optional | User defined name for the merchant. Used by the customer to identify the merchant. Not used by the system to process payments |
| `name` | [`CustomerNameEntity2`](../../doc/models/customer-name-entity-2.md) | Optional | Name of the merchant used to execute the payment |
| `address` | [`DeliveryAddress2`](../../doc/models/delivery-address-2.md) | Optional | Address of the merchant used to execute the payment |
| `phone` | [`TelephoneNumber2`](../../doc/models/telephone-number-2.md) | Optional | Phone number of the merchant used to execute the payment |
| `merchant_account_ids` | `Array[String]` | Optional | Account identifier(s) the customer has with the merchant |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_for_update_entity = MerchantForUpdateEntity.new(
  display_name: 'displayName8',
  name: CustomerNameEntity2.new(
    first: 'first6',
    middle: 'middle6',
    last: 'last0',
    suffix: 'suffix0',
    prefix: 'prefix8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  address: DeliveryAddress2.new(
    line1: 'line18',
    line2: 'line20',
    line3: 'line38',
    city: 'city6',
    region: 'region2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  phone: TelephoneNumber2.new(
    type: TelephoneNumberPurpose2::BOTH,
    country: 'country4',
    number: 'number8',
    network: TelephoneNetwork::LANDLINE,
    primary: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  merchant_account_ids: [
    'merchantAccountIds6'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

