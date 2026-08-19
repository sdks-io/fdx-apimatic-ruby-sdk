
# Buy Now Pay Later Transaction Entity

A buy now pay later transaction

*This model accepts additional fields of type Object.*

## Structure

`BuyNowPayLaterTransactionEntity`

## Inherits From

[`Transaction`](../../doc/models/transaction.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bnpl_status` | [`AccountStatus1`](../../doc/models/account-status-1.md) | Optional | Buy Now, Pay Later item status. One of: `OPEN`, `CLOSED`, `PENDINGOPEN`, `PENDINGCLOSE`, `PAID`, `DELINQUENT`, `NEGATIVECURRENTBALANCE`, `RESTRICTED` |
| `fees` | `Float` | Optional | Fees charged on the buy now pay later purchase |
| `next_payment_amount` | `Float` | Optional | Amount of next payment |
| `next_payment_date` | `Date` | Optional | Due date of next payment |
| `purchase_details` | [`BuyNowPayLaterPurchaseDetails1`](../../doc/models/buy-now-pay-later-purchase-details-1.md) | Optional | Buy now pay later details |
| `payment_details` | [`PaymentDetailsEntity1`](../../doc/models/payment-details-entity-1.md) | Optional | Breakdown of payment details |
| `outstanding_balance` | `Float` | Optional | The outstanding balance on the buy now pay later purchase |
| `transaction_type` | [`BuyNowPayLaterTransactionType2`](../../doc/models/buy-now-pay-later-transaction-type-2.md) | Optional | The transaction type; one of `CHECK`, `PAYMENT`, `FEE`, `ADJUSTMENT`, `INTEREST`, `PURCHASE` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
buy_now_pay_later_transaction_entity = BuyNowPayLaterTransactionEntity.new(
  bnpl_status: AccountStatus1::NEGATIVECURRENTBALANCE,
  fees: 229.62,
  next_payment_amount: 196.12,
  next_payment_date: Date.iso8601('2021-07-15'),
  purchase_details: BuyNowPayLaterPurchaseDetails1.new(
    payment_frequency: EventFrequency3::WEEKLY,
    payment_frequency_multiplier: 19.42,
    number_of_payments: 175.68,
    original_principal: 37.7,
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
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  account_id: 'accountId4',
  transaction_id: 'transactionId4',
  posted_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  transaction_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  description: 'description6',
  account_category: 'Buy Now Pay Later Transaction entity',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

