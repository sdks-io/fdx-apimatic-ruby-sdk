
# Transaction Payee Entity

Primary demographic information for payee on a transaction; name, location, contact phone

*This model accepts additional fields of type Object.*

## Structure

`TransactionPayeeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_name` | [`BusinessName5`](../../doc/models/business-name-5.md) | Optional | Name when payee is a merchant, typically a business from which goods or services are rendered |
| `merchant_id` | `String` | Optional | Merchant identifier (MID) for card processing<br><br>**Constraints**: *Maximum Length*: `256` |
| `individual_name` | [`IndividualName7`](../../doc/models/individual-name-7.md) | Optional | Name when payee is an individual |
| `address` | [`DeliveryAddress1`](../../doc/models/delivery-address-1.md) | Optional | Address of the payee who received the payment |
| `phone` | [`TelephoneNumber3`](../../doc/models/telephone-number-3.md) | Optional | Phone number of the payee who received the payment |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transaction_payee_entity = TransactionPayeeEntity.new(
  merchant_name: BusinessName5.new(
    name1: 'name10',
    name2: 'name24',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  merchant_id: 'merchantId4',
  individual_name: IndividualName7.new(
    first: 'first0',
    middle: 'middle0',
    last: 'last4',
    suffix: 'suffix4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  address: DeliveryAddress1.new(
    line1: 'line18',
    line2: 'line20',
    line3: 'line38',
    city: 'city6',
    region: 'region2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  phone: TelephoneNumber3.new(
    type: TelephoneNumberPurpose2::BOTH,
    country: 'country4',
    number: 'number8',
    network: TelephoneNetwork::LANDLINE,
    primary: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

