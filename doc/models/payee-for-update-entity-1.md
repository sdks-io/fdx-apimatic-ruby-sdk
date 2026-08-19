
# Payee for Update Entity 1

The data of the Payee to be updated

*This model accepts additional fields of type Object.*

## Structure

`PayeeForUpdateEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant` | [`MerchantForUpdateEntity1`](../../doc/models/merchant-for-update-entity-1.md) | Required | When payee is a merchant, typically a business from which goods or services are rendered, this field will be populated |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payee_for_update_entity1 = PayeeForUpdateEntity1.new(
  merchant: MerchantForUpdateEntity1.new(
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
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

