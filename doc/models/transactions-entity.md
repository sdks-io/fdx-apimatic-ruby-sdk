
# Transactions Entity

Optionally paginated array of transactions

*This model accepts additional fields of type Object.*

## Structure

`TransactionsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Page keys for navigating result sets |
| `links` | [`PageMetadataLinks1`](../../doc/models/page-metadata-links-1.md) | Optional | Resource URLs for navigating result sets |
| `transactions` | Array[[Buy Now Pay Later Transaction entity](../../doc/models/buy-now-pay-later-transaction-entity.md) \| [Commercial Transaction entity](../../doc/models/commercial-transaction-entity.md) \| [Deposit Transaction entity](../../doc/models/deposit-transaction-entity.md) \| [Digital Wallet Transaction entity](../../doc/models/digital-wallet-transaction-entity.md) \| [Insurance Transaction entity](../../doc/models/insurance-transaction-entity.md) \| [Investment Transaction entity](../../doc/models/investment-transaction-entity.md) \| [Line of Credit Transaction entity](../../doc/models/line-of-credit-transaction-entity.md) \| [Loan Transaction entity](../../doc/models/loan-transaction-entity.md)] \| nil | Optional | This is Array of a container for one-of cases. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transactions_entity = TransactionsEntity.new(
  page: PageMetadata.new(
    next_offset: 'nextOffset4',
    next_page_key: 'nextPageKey8',
    prev_offset: 'prevOffset0',
    previous_page_key: 'previousPageKey6',
    total_elements: 88,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  links: PageMetadataLinks1.new(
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
  transactions: [
    BuyNowPayLaterTransactionEntity.new(
      bnpl_status: AccountStatus1::PENDINGOPEN,
      fees: 18.94,
      next_payment_amount: 241.44,
      next_payment_date: Date.iso8601('2016-03-13'),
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
      posted_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      transaction_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      description: 'description6',
      account_category: 'Buy Now Pay Later Transaction entity',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    BuyNowPayLaterTransactionEntity.new(
      bnpl_status: AccountStatus1::PENDINGOPEN,
      fees: 18.94,
      next_payment_amount: 241.44,
      next_payment_date: Date.iso8601('2016-03-13'),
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
      posted_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      transaction_timestamp: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      description: 'description6',
      account_category: 'Buy Now Pay Later Transaction entity',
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

