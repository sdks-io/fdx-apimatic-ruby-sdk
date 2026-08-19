
# Account Payment Network

This provides details required to execute a transaction against the account within the payment network. Replaces data elements formerly on `AccountDescriptor` and `Account`. If identifier is `ACCOUNT_NUMBER` or `IBAN` this is sensitive data which should only be exchanged if encrypted. For detailed information on implementing encryption see the FDX CSDF API Security Model document's "Part 2 FDX Message Encryption" in the Security folder of the latest FDX Release download.

*This model accepts additional fields of type Object.*

## Structure

`AccountPaymentNetwork`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_network_id` | `String` | Optional | The unique identifier for a payment network pair of `bankId` and account `identifier`. Can be used across multiple payment network types if the `bankId` and account `identifier` pair are also valid across those payment network types. In that case lifecycle events and change requests for the `paymentNetworkId` may need to also specify the applicable payment network type(s) |
| `bank_id` | `String` | Required | Bank identifier used by the payment network. Typically the 9-digit routing transit number (RTN) associated with the account number at a US institution. FDX v6.3 adds separate bankInstitutionId and bankTransitId properties and deprecates the prior approach to use this field for concatenated Canadian Institution IDs. Can also be BIC (SWIFT code) for international transfers or omitted entirely if not needed, such as for IBAN transfers or Canadian institutions. |
| `bank_id_type` | [`BankIdType2`](../../doc/models/bank-id-type-2.md) | Optional | If not specified, bankId should be interpreted as ABA for US accounts and be omitted for Canadian accounts (which use bankInstitutionId and bankTransitId) |
| `identifier` | `String` | Required | The number used to identify the account within the payment network |
| `identifier_type` | [`PaymentNetworkIdentifierType3`](../../doc/models/payment-network-identifier-type-3.md) | Required | The type of account `identifier` e.g. `ACCOUNT_NUMBER`, `IBAN`, or `TOKENIZED_ACCOUNT_NUMBER` |
| `status` | [`AccountPaymentNetworkStatus2`](../../doc/models/account-payment-network-status-2.md) | Optional | Current status of the account `identifier` and `bankId` pair for this payment network, one of `ACTIVE`, `SUSPENDED` or `REVOKED` |
| `type` | [`PaymentNetworkType4`](../../doc/models/payment-network-type-4.md) | Required | Type of Canadian or U.S. payment network on which the account can be used |
| `transfer_in` | `TrueClass \| FalseClass` | Optional | Can transfer funds to the account using this information |
| `transfer_out` | `TrueClass \| FalseClass` | Optional | Can transfer funds from the account over this payment network |
| `supports_request_for_payment` | `TrueClass \| FalseClass` | Optional | Can receive Request for Payments |
| `transfer_limits` | [`IncomingAndOutgoingTransferLimits2`](../../doc/models/incoming-and-outgoing-transfer-limits-2.md) | Optional | The amount limits for transfers over this payment network |
| `bank_institution_id` | `String` | Optional | The Canadian 3-digit Institution (FID) associated with the account number, including leading zeros<br><br>**Constraints**: *Pattern*: `^[0-9]{3}$` |
| `bank_transit_id` | `String` | Optional | The Canadian 5-digit Transit number associated with the account number, including leading zeros<br><br>**Constraints**: *Pattern*: `^[0-9]{5}$` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account_payment_network = AccountPaymentNetwork.new(
  bank_id: 'bankId4',
  identifier: 'identifier6',
  identifier_type: PaymentNetworkIdentifierType3::IBAN,
  type: PaymentNetworkType4::US_CHECK,
  payment_network_id: 'paymentNetworkId8',
  bank_id_type: BankIdType2::CA_ROUTING_NUMBER,
  status: AccountPaymentNetworkStatus2::ACTIVE,
  transfer_in: false,
  transfer_out: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

