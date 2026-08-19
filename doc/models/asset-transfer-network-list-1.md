
# Asset Transfer Network List 1

AssetTransferNetworkList array as a JSON response if not encrypted, or as the JSON payload which is encrypted for an application/jwt response

*This model accepts additional fields of type Object.*

## Structure

`AssetTransferNetworkList1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `asset_transfer_networks` | [`Array[AssetTransferNetwork]`](../../doc/models/asset-transfer-network.md) | Optional | Array of asset transfer networks |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
asset_transfer_network_list1 = AssetTransferNetworkList1.new(
  asset_transfer_networks: [
    AssetTransferNetwork.new(
      identifier: 'identifier0',
      identifier_type: PaymentNetworkIdentifierType1::IBAN,
      institution_name: 'institutionName0',
      institution_id: 'institutionId6',
      type: AssetTransferType2::US_DTC,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    AssetTransferNetwork.new(
      identifier: 'identifier0',
      identifier_type: PaymentNetworkIdentifierType1::IBAN,
      institution_name: 'institutionName0',
      institution_id: 'institutionId6',
      type: AssetTransferType2::US_DTC,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

