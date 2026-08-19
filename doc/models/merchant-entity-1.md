
# Merchant Entity 1

When payee is a merchant, typically a business from which goods or services are rendered, this field will be populated

*This model accepts additional fields of type Object.*

## Structure

`MerchantEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `display_name` | `String` | Optional | User defined name for the merchant. Used by the customer to identify the merchant. Not used by the system to process payments |
| `name` | [`CustomerNameEntity2`](../../doc/models/customer-name-entity-2.md) | Optional | Name of the merchant used to execute the payment |
| `address` | [`DeliveryAddress2`](../../doc/models/delivery-address-2.md) | Optional | Address of the merchant used to execute the payment |
| `phone` | [`TelephoneNumber2`](../../doc/models/telephone-number-2.md) | Optional | Phone number of the merchant used to execute the payment |
| `merchant_account_ids` | `Array[String]` | Optional | Account identifier(s) the customer has with the merchant |
| `payee_id` | `String` | Optional | Persistent unique identifier for a merchant payee<br><br>**Constraints**: *Maximum Length*: `256` |
| `status` | [`PartyStatus3`](../../doc/models/party-status-3.md) | Required | Defines the Merchant's lifecycle |
| `expires_timestamp` | `DateTime` | Optional | Describes when the entity will be automatically deleted. The entity will not go into the "DELETED" state. If this value is null or not provided, the entity will not expire automatically |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_entity1 = MerchantEntity1.new(
  status: PartyStatus3::ACTIVE,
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
    'merchantAccountIds6',
    'merchantAccountIds7',
    'merchantAccountIds8'
  ],
  expires_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

