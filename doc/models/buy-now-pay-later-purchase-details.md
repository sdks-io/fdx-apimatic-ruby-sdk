
# Buy Now Pay Later Purchase Details

A Buy Now Pay Later purchase details

*This model accepts additional fields of type Object.*

## Structure

`BuyNowPayLaterPurchaseDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_frequency` | [`EventFrequency3`](../../doc/models/event-frequency-3.md) | Optional | Defines how often the payment repeats |
| `payment_frequency_multiplier` | `Float` | Optional | If present multiplies the paymentFrequency eg. every 3 weeks, otherwise defaults to 1 |
| `number_of_payments` | `Float` | Optional | The number of payments expected |
| `original_principal` | `Float` | Optional | The buy now pay later purchase price |
| `transaction_payee` | [`TransactionPayeeEntity1`](../../doc/models/transaction-payee-entity-1.md) | Optional | The payee for the buy now pay later item |
| `bills` | [`Array[BillEntity]`](../../doc/models/bill-entity.md) | Optional | Payments due on the buy now pay later account |
| `scheduled_payments` | [`Array[ScheduledPaymentEntity]`](../../doc/models/scheduled-payment-entity.md) | Optional | Array of payments scheduled |
| `charged_interest` | [`InterestRateEntity8`](../../doc/models/interest-rate-entity-8.md) | Optional | The periodic interest rate charged on the purchase |
| `purchase_apr` | `Float` | Optional | The APR on the buy now pay later purchase, if the purchase is interest-bearing |
| `purchase_timestamp` | `DateTime` | Optional | When the buy now pay later item was purchased |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
buy_now_pay_later_purchase_details = BuyNowPayLaterPurchaseDetails.new(
  payment_frequency: EventFrequency3::FOURWEEKS,
  payment_frequency_multiplier: 9.5,
  number_of_payments: 70.4,
  original_principal: 27.78,
  transaction_payee: TransactionPayeeEntity1.new(
    merchant_name: BusinessName5.new(
      name1: 'name10',
      name2: 'name24',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    merchant_id: 'merchantId8',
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
  ),
  purchase_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

