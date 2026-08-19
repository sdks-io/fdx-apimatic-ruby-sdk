
# Payments Entity

A list of payments

*This model accepts additional fields of type Object.*

## Structure

`PaymentsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Page keys for navigating result sets |
| `updates` | [`UpdatesMetadataEntity2`](../../doc/models/updates-metadata-entity-2.md) | Optional | Update IDs for retrieving updates since query |
| `links` | [`SynchronizableArrayLinksEntity2`](../../doc/models/synchronizable-array-links-entity-2.md) | Optional | Resource URLs for navigating result sets |
| `payments` | [`Array[PaymentEntity]`](../../doc/models/payment-entity.md) | Required | Payments retrieved by the operation |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payments_entity = PaymentsEntity.new(
  payments: [
    PaymentEntity.new(
      from_account_id: 'fromAccountId6',
      to_payee_id: 'toPayeeId0',
      amount: 160.74,
      due_date: Date.iso8601('2021-07-15'),
      payment_id: 'paymentId4',
      status: PaymentStatus3::CANCELLED,
      description: 'description2',
      merchant_account_id: 'merchantAccountId0',
      recurring_payment_id: 'recurringPaymentId4',
      scheduled_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
      processed_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
      failed_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
      cancelled_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
      started_processing_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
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
  updates: UpdatesMetadataEntity2.new(
    next_update_id: 'nextUpdateId4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  links: SynchronizableArrayLinksEntity2.new(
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
    updates: HateoasLink6.new(
      href: 'href2',
      action: HttpActionType2::PATCH,
      rel: 'rel6',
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
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

