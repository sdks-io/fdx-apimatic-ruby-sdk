
# Remittance 2

Remittance details for the transaction

*This model accepts additional fields of type Object.*

## Structure

`Remittance2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_id` | `String` | Optional | An ID for the payment from the external payment rail. For SWIFT wires this will be Unique End-to-End Transaction Reference (UETR)<br><br>**Constraints**: *Maximum Length*: `256` |
| `type` | [`PaymentNetworkType1`](../../doc/models/payment-network-type-1.md) | Optional | The payment rail of the transaction, such as `SWIFT_WIRE` |
| `value_date` | `Date` | Optional | Date that the payment is executed |
| `payment_status` | [`RemittanceStatus2`](../../doc/models/remittance-status-2.md) | Optional | Status of the transaction from the payment rail, including one of `IN_PROGRESS`, `FAILED`, `CANCELLED`, `REJECTED` or `COMPLETED` |
| `exchange_rate` | `Float` | Optional | Exchange rate used to convert the instructed amount, if the source currency is different from the received currency |
| `source_currency` | [`Iso4217CurrencyCode2`](../../doc/models/iso-4217-currency-code-2.md) | Optional | The ISO 4217 code of the currency of the source account |
| `debtor` | [`RemittanceParty3`](../../doc/models/remittance-party-3.md) | Optional | Identification of the debtor party to the transaction for the funds source, can include `accountNumber` which is sensitive data and should be encrypted |
| `creditor` | [`RemittanceParty1`](../../doc/models/remittance-party-1.md) | Optional | Identification of the creditor party to the transaction for the funds received, can include `accountNumber` which is sensitive data and should be encrypted |
| `fi_attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | Array of additional remittance attributes. This can include SWIFT tags such as '20', '70', '71A', '72' and etc, or similar custom fields from other rails |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
remittance2 = Remittance2.new(
  payment_id: 'paymentId2',
  type: PaymentNetworkType1::CA_ACSS,
  value_date: Date.iso8601('2021-07-15'),
  payment_status: RemittanceStatus2::COMPLETED,
  exchange_rate: 7.06,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

