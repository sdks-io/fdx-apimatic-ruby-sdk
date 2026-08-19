# Recurring Payments

```ruby
recurring_payments_controller = client.recurring_payments
```

## Class Name

`RecurringPaymentsController`

## Methods

* [Search for Recurring Payments](../../doc/controllers/recurring-payments.md#search-for-recurring-payments)
* [Schedule Recurring Payment](../../doc/controllers/recurring-payments.md#schedule-recurring-payment)
* [Get Recurring Payment](../../doc/controllers/recurring-payments.md#get-recurring-payment)
* [Update Recurring Payment](../../doc/controllers/recurring-payments.md#update-recurring-payment)
* [Cancel Recurring Payment](../../doc/controllers/recurring-payments.md#cancel-recurring-payment)
* [Get Payments for Recurring Payment](../../doc/controllers/recurring-payments.md#get-payments-for-recurring-payment)


# Search for Recurring Payments

Search for recurring payments

:information_source: **Note** This endpoint does not require authentication.

```ruby
def search_for_recurring_payments(x_fapi_interaction_id,
                                  fdx_api_actor_type: nil,
                                  fdx_api_data_provider_id: nil,
                                  fdx_api_data_recipient_id: nil,
                                  updated_since: nil,
                                  offset: nil,
                                  page_key: nil,
                                  limit: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `updated_since` | `String` | Query, Optional | Return items that have been created or updated since the nextUpdateId<br><br>**Constraints**: *Maximum Length*: `256` |
| `offset` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Deprecated in favor of PageKeyQuery, will be removed with a future major release |
| `page_key` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Pagination can be implemented per provider's preference |
| `limit` | `Integer` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RecurringPaymentsEntity`](../../doc/models/recurring-payments-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = recurring_payments_controller.search_for_recurring_payments(
  x_fapi_interaction_id,
  fdx_api_actor_type: fdx_api_actor_type,
  fdx_api_data_recipient_id: fdx_api_data_recipient_id
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "page": {
    "nextPageKey": "next-pagekey-123-xyz",
    "previousPageKey": "prev-pagekey-456-abc",
    "totalElements": 100
  },
  "updates": {
    "nextUpdateId": "next-update-id-456-krl"
  },
  "links": {
    "next": {
      "href": "/recurring-payments?pageKey=next-pagekey-123-xyz"
    },
    "prev": {
      "href": "/recurring-payments?pageKey=prev-pagekey-456-abc"
    },
    "updates": {
      "href": "/recurring-payments?updatedSince=next-update-id-456-krl"
    }
  },
  "recurringPayments": [
    {
      "frequency": "MONTHLY",
      "duration": {
        "type": "NUMBEROFTIMES",
        "numberOfTimes": 12
      },
      "fromAccountId": "ACCOUNT-123",
      "toPayeeId": "PAYEE-ABC",
      "amount": 10.99,
      "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
      "dueDate": "2021-08-17",
      "recurringPaymentId": "RECURRING-PAYMENT-485",
      "cancelledTimestamp": "2021-03-14T13:29:19+0000",
      "status": "CANCELLED"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Data not found for request parameters | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Schedule Recurring Payment

Schedule a recurring payment

:information_source: **Note** This endpoint does not require authentication.

```ruby
def schedule_recurring_payment(x_fapi_interaction_id,
                               idempotency_key,
                               fdx_api_actor_type: nil,
                               fdx_api_data_provider_id: nil,
                               fdx_api_data_recipient_id: nil,
                               body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `idempotency_key` | `String` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `body` | [`RecurringPaymentForUpdateEntity1`](../../doc/models/recurring-payment-for-update-entity-1.md) | Body, Optional | - |

## Response Type

**200**: Duplicate Recurring Payment

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RecurringPaymentEntity`](../../doc/models/recurring-payment-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

idempotency_key = 'idempotency-key4'

body = RecurringPaymentForUpdateEntity1.new(
  frequency: EventFrequency3::MONTHLY,
  from_account_id: 'ACCOUNT-123',
  to_payee_id: 'PAYEE-ABC',
  amount: 10.99,
  due_date: Date.iso8601('2021-08-17'),
  duration: RecurringPaymentDurationEntity2.new(
    type: RecurringPaymentDurationType2::NUMBEROFTIMES,
    number_of_times: 12
  ),
  merchant_account_id: 'MERCHANT-ACCOUNT-ID-0001'
)

result = recurring_payments_controller.schedule_recurring_payment(
  x_fapi_interaction_id,
  idempotency_key,
  body: body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "frequency": "MONTHLY",
  "duration": {
    "type": "NUMBEROFTIMES",
    "numberOfTimes": 12
  },
  "fromAccountId": "ACCOUNT-123",
  "toPayeeId": "PAYEE-ABC",
  "amount": 10.99,
  "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
  "dueDate": "2021-08-17",
  "recurringPaymentId": "RECURRING-PAYMENT-485",
  "status": "SCHEDULED"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Request is invalid | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Requested payment is invalid | [`ErrorException`](../../doc/models/error-exception.md) |
| 409 | Duplicate Request | [`RecurringPaymentEntityErrorException`](../../doc/models/recurring-payment-entity-error-exception.md) |
| 422 | Account type not supported | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Recurring Payment

Get a recurring payment

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_recurring_payment(x_fapi_interaction_id,
                          recurring_payment_id,
                          fdx_api_actor_type: nil,
                          fdx_api_data_provider_id: nil,
                          fdx_api_data_recipient_id: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `recurring_payment_id` | `String` | Template, Required | Recurring Payment Identifier. Uniquely identifies a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RecurringPaymentEntity`](../../doc/models/recurring-payment-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

recurring_payment_id = 'recurringPaymentId2'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = recurring_payments_controller.get_recurring_payment(
  x_fapi_interaction_id,
  recurring_payment_id,
  fdx_api_actor_type: fdx_api_actor_type,
  fdx_api_data_recipient_id: fdx_api_data_recipient_id
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "frequency": "MONTHLY",
  "duration": {
    "type": "NUMBEROFTIMES",
    "numberOfTimes": 12
  },
  "fromAccountId": "ACCOUNT-123",
  "toPayeeId": "PAYEE-ABC",
  "amount": 10.99,
  "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
  "dueDate": "2021-08-17",
  "recurringPaymentId": "RECURRING-PAYMENT-485",
  "status": "SCHEDULED"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | A recurring payment with provided ID was not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Update Recurring Payment

Update a recurring payment

:information_source: **Note** This endpoint does not require authentication.

```ruby
def update_recurring_payment(x_fapi_interaction_id,
                             recurring_payment_id,
                             idempotency_key,
                             fdx_api_actor_type: nil,
                             fdx_api_data_provider_id: nil,
                             fdx_api_data_recipient_id: nil,
                             body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `recurring_payment_id` | `String` | Template, Required | Recurring Payment Identifier. Uniquely identifies a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `idempotency_key` | `String` | Header, Required | Used to de-duplicate requests<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `body` | [`RecurringPaymentForUpdateEntity2`](../../doc/models/recurring-payment-for-update-entity-2.md) | Body, Optional | - |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RecurringPaymentEntity`](../../doc/models/recurring-payment-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

recurring_payment_id = 'recurringPaymentId2'

idempotency_key = 'idempotency-key4'

body = RecurringPaymentForUpdateEntity2.new(
  frequency: EventFrequency3::MONTHLY,
  from_account_id: 'ACCOUNT-890',
  to_payee_id: 'PAYEE-XYZ',
  amount: 5,
  due_date: Date.iso8601('2021-08-30'),
  duration: RecurringPaymentDurationEntity2.new(
    type: RecurringPaymentDurationType2::NUMBEROFTIMES,
    number_of_times: 12
  )
)

result = recurring_payments_controller.update_recurring_payment(
  x_fapi_interaction_id,
  recurring_payment_id,
  idempotency_key,
  body: body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "frequency": "MONTHLY",
  "duration": {
    "type": "NUMBEROFTIMES",
    "numberOfTimes": 12
  },
  "fromAccountId": "ACCOUNT-123",
  "toPayeeId": "PAYEE-ABC",
  "amount": 10.99,
  "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
  "dueDate": "2021-08-17",
  "recurringPaymentId": "RECURRING-PAYMENT-485",
  "status": "SCHEDULED"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Request is invalid | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Requested recurring payment change is invalid | [`ErrorException`](../../doc/models/error-exception.md) |
| 409 | Duplicate Request | [`RecurringPaymentEntityErrorException`](../../doc/models/recurring-payment-entity-error-exception.md) |
| 422 | Account type not supported | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Cancel Recurring Payment

Cancel a recurring payment

:information_source: **Note** This endpoint does not require authentication.

```ruby
def cancel_recurring_payment(x_fapi_interaction_id,
                             recurring_payment_id,
                             fdx_api_actor_type: nil,
                             fdx_api_data_provider_id: nil,
                             fdx_api_data_recipient_id: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `recurring_payment_id` | `String` | Template, Required | Recurring Payment Identifier. Uniquely identifies a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RecurringPaymentEntity`](../../doc/models/recurring-payment-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

recurring_payment_id = 'recurringPaymentId2'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = recurring_payments_controller.cancel_recurring_payment(
  x_fapi_interaction_id,
  recurring_payment_id,
  fdx_api_actor_type: fdx_api_actor_type,
  fdx_api_data_recipient_id: fdx_api_data_recipient_id
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "frequency": "MONTHLY",
  "duration": {
    "type": "NUMBEROFTIMES",
    "numberOfTimes": 12
  },
  "fromAccountId": "ACCOUNT-123",
  "toPayeeId": "PAYEE-ABC",
  "amount": 10.99,
  "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
  "dueDate": "2021-08-17",
  "recurringPaymentId": "RECURRING-PAYMENT-485",
  "cancelledTimestamp": "2021-03-14T13:29:19+0000",
  "status": "CANCELLED"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Recurring payment cannot be modified or cancelled at this time. Likely due to the state that it is in | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | A recurring payment with provided ID was not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Payments for Recurring Payment

Search for payments associated with the recurring payment

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_payments_for_recurring_payment(x_fapi_interaction_id,
                                       recurring_payment_id,
                                       fdx_api_actor_type: nil,
                                       fdx_api_data_provider_id: nil,
                                       fdx_api_data_recipient_id: nil,
                                       updated_since: nil,
                                       offset: nil,
                                       page_key: nil,
                                       limit: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `recurring_payment_id` | `String` | Template, Required | Recurring Payment Identifier. Uniquely identifies a recurring payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `updated_since` | `String` | Query, Optional | Return items that have been created or updated since the nextUpdateId<br><br>**Constraints**: *Maximum Length*: `256` |
| `offset` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Deprecated in favor of PageKeyQuery, will be removed with a future major release |
| `page_key` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Pagination can be implemented per provider's preference |
| `limit` | `Integer` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PaymentsEntity`](../../doc/models/payments-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

recurring_payment_id = 'recurringPaymentId2'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = recurring_payments_controller.get_payments_for_recurring_payment(
  x_fapi_interaction_id,
  recurring_payment_id,
  fdx_api_actor_type: fdx_api_actor_type,
  fdx_api_data_recipient_id: fdx_api_data_recipient_id
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "page": {
    "nextPageKey": "next-pagekey-123-xyz",
    "previousPageKey": "prev-pagekey-456-abc",
    "totalElements": 100
  },
  "updates": {
    "nextUpdateId": "next-update-id-456-krl"
  },
  "links": {
    "next": {
      "href": "/recurring-payment/RECURRING-PAYMENT-485/payments?pageKey=next-pagekey-123-xyz"
    },
    "prev": {
      "href": "/recurring-payment/RECURRING-PAYMENT-485/payments?pageKey=prev-pagekey-456-abc"
    },
    "updates": {
      "href": "/recurring-payment/RECURRING-PAYMENT-485/payments?updatedSince=next-update-id-456-krl"
    }
  },
  "payments": [
    {
      "fromAccountId": "ACCOUNT-123",
      "toPayeeId": "PAYEE-ABC",
      "amount": 10.99,
      "merchantAccountId": "MERCHANT-ACCOUNT-ID-0001",
      "dueDate": "2021-08-17",
      "paymentId": "PAYMENT-213",
      "recurringPaymentId": "RECURRING-PAYMENT-485",
      "processedTimestamp": "2021-03-15T13:29:19+0000",
      "startedProcessingTimestamp": "2021-03-14T13:29:19+0000",
      "status": "PROCESSED",
      "links": [
        {
          "href": "/recurring-payment/RECURRING-PAYMENT-458",
          "rel": "recurringPayment"
        }
      ]
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | A recurring payment with provided ID was not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

