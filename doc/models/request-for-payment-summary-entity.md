
# Request for Payment Summary Entity

Summary information for a prior request for payment

*This model accepts additional fields of type Object.*

## Structure

`RequestForPaymentSummaryEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `rfp_id` | `String` | Optional | Uniquely identifies a request for payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `account_id` | `String` | Optional | ID of the account used to source funds for payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `amount` | `Float` | Optional | Amount for the payment. Must be positive<br><br>**Constraints**: `>= 0` |
| `currency_code` | [`Iso4217CurrencyCode6`](../../doc/models/iso-4217-currency-code-6.md) | Optional | Currency code if it is different from the account's currency |
| `payee` | [`PayeeEntity1`](../../doc/models/payee-entity-1.md) | Optional | The payee merchant to receive funds from the payment, can be extended to support additional types of payees |
| `due_date` | `Date` | Optional | Date that the funds are being requested to be delivered |
| `status` | [`RequestForPaymentStatus2`](../../doc/models/request-for-payment-status-2.md) | Optional | The current status of the request for payment |
| `description` | `String` | Optional | The purpose of the request for payment as provided by consumer or payment-requesting app |
| `link` | [`HateoasLink7`](../../doc/models/hateoas-link-7.md) | Optional | Resource URL for retrieving full request for payment details |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
request_for_payment_summary_entity = RequestForPaymentSummaryEntity.new(
  rfp_id: 'rfpId6',
  account_id: 'accountId4',
  amount: 197.96,
  currency_code: Iso4217CurrencyCode6::CVE,
  payee: PayeeEntity1.new(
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
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  due_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

