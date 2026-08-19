
# Account Payment Networks

An array of payment networks supported by the account. If array contains `ACCOUNT_NUMBER` identifiers which are not masked this is sensitive data which should only be exchanged if encrypted. For detailed information on implementing encryption see the FDX CSDF API Security Model document's "Part 2 FDX Message Encryption" in the Security folder of the latest FDX Release download

*This model accepts additional fields of type Object.*

## Structure

`AccountPaymentNetworks`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata5`](../../doc/models/page-metadata-5.md) | Optional | Page keys for navigating result sets. Pagination for `/accounts/{accountId}/payment-network` is deprecated in v6.5 |
| `links` | [`PageMetadataLinks4`](../../doc/models/page-metadata-links-4.md) | Optional | Resource URLs for navigating result sets. Pagination for `/accounts/{accountId}/payment-network` is deprecated in v6.5 |
| `payment_networks` | [`Array[AccountPaymentNetwork]`](../../doc/models/account-payment-network.md) | Optional | Array of payment networks |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account_payment_networks = AccountPaymentNetworks.new(
  page: PageMetadata5.new(
    next_offset: 'nextOffset4',
    next_page_key: 'nextPageKey8',
    prev_offset: 'prevOffset0',
    previous_page_key: 'previousPageKey6',
    total_elements: 88,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  links: PageMetadataLinks4.new(
    mnext: HateoasLink1.new(
      href: 'href4',
      action: HttpActionType2::DELETE,
      rel: 'rel8',
      types: [
        ContentTypes::ENUM_APPLICATIONZIP
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    prev: HateoasLink2.new(
      href: 'href8',
      action: HttpActionType2::GET,
      rel: 'rel2',
      types: [
        ContentTypes::ENUM_APPLICATIONZIP
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_networks: [
    AccountPaymentNetwork.new(
      bank_id: 'bankId0',
      identifier: 'identifier2',
      identifier_type: PaymentNetworkIdentifierType3::ACCOUNT_NUMBER,
      type: PaymentNetworkType4::CA_ACSS,
      payment_network_id: 'paymentNetworkId8',
      bank_id_type: BankIdType2::US_ABA_NUMBER,
      status: AccountPaymentNetworkStatus2::SUSPENDED,
      transfer_in: false,
      transfer_out: false,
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

