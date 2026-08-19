
# Payee Entity 1

The payee merchant to receive funds from the payment, can be extended to support additional types of payees

*This model accepts additional fields of type Object.*

## Structure

`PayeeEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant` | [`MerchantEntity1`](../../doc/models/merchant-entity-1.md) | Required | When payee is a merchant, typically a business from which goods or services are rendered, this field will be populated |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payee_entity1 = PayeeEntity1.new(
  merchant: MerchantEntity1.new(
    status: PartyStatus3::ACTIVE,
    display_name: 'displayName2',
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
    expires_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

