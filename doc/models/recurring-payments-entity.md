
# Recurring Payments Entity

A list of recurring payments

*This model accepts additional fields of type Object.*

## Structure

`RecurringPaymentsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Page keys for navigating result sets |
| `updates` | [`UpdatesMetadataEntity2`](../../doc/models/updates-metadata-entity-2.md) | Optional | Update IDs for retrieving updates since query |
| `links` | [`SynchronizableArrayLinksEntity2`](../../doc/models/synchronizable-array-links-entity-2.md) | Optional | Resource URLs for navigating result sets |
| `recurring_payments` | [`Array[RecurringPaymentEntity]`](../../doc/models/recurring-payment-entity.md) | Required | Recurring payments retrieved by the operation |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recurring_payments_entity = RecurringPaymentsEntity.new(
  recurring_payments: [
    RecurringPaymentEntity.new(
      frequency: EventFrequency3::ONETIME,
      from_account_id: 'fromAccountId4',
      to_payee_id: 'toPayeeId8',
      amount: 24.72,
      due_date: Date.iso8601('2021-07-15'),
      status: RecurringPaymentStatus2::PROCESSED,
      duration: RecurringPaymentDurationEntity2.new(
        type: RecurringPaymentDurationType2::NOEND,
        number_of_times: 181.2,
        end_date: Date.iso8601('2016-03-13'),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      description: 'description0',
      merchant_account_id: 'merchantAccountId8',
      recurring_payment_id: 'recurringPaymentId2',
      scheduled_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
      cancelled_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
      processed_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
      failed_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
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

