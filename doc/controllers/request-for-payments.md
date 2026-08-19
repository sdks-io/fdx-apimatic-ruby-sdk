# Request for Payments

```ruby
request_for_payments_controller = client.request_for_payments
```

## Class Name

`RequestForPaymentsController`

## Methods

* [Search for Request for Payments](../../doc/controllers/request-for-payments.md#search-for-request-for-payments)
* [Get Request for Payment](../../doc/controllers/request-for-payments.md#get-request-for-payment)


# Search for Request for Payments

Search for request for payments

:information_source: **Note** This endpoint does not require authentication.

```ruby
def search_for_request_for_payments(x_fapi_interaction_id,
                                    fdx_api_actor_type: nil,
                                    fdx_api_data_provider_id: nil,
                                    fdx_api_data_recipient_id: nil,
                                    account_id: nil,
                                    start_date: nil,
                                    end_date: nil,
                                    status: nil,
                                    updated_since: nil,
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
| `account_id` | `String` | Query, Optional | Account Identifier for use in searching or authorization. Optional |
| `start_date` | `Date` | Query, Optional | Start date for use in retrieval of elements (ISO 8601 format). Provider to define the date ranges and behaviors they will support. Example of defined behavior:<br><br>- Recipients need to either specify both start date and end date or neither.<br>  If both start date and end date are not specified; default provided.<br>  Default range: 7 Days of past data. (Today's date - 6 days both dates are inclusive)<br>- Recipient can specify the same start date and end date.<br>  The returned data will reflect transactions from that date<br>- If start date and end date both are specified and if start date is later than end date,<br>  return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec<br>- If start Date and end date both are specified and if start date is older than what the Data Provider supports,<br>  then the Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec.<br>  Example: If today is 5/14/2024 and the DP supports 24 months, the start date should be 5/14/2022 and newer;<br>  it should not be 5/13/2022 or older<br>- If start date is specified but end date is not specified or vice versa;<br>  Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec |
| `end_date` | `Date` | Query, Optional | End date for use in retrieval of elements (ISO 8601 format). Provider to define the date ranges and behaviors they will support. Example of defined behavior:<br><br>- Recipients need to either specify both start date and end date or neither.<br>  If both start date and end date are not specified; default provided.<br>  Default range: 7 Days of past data. (Today's date - 6 days both dates are inclusive)<br>- Recipient can specify the same start date and end date. The returned data will reflect transactions from that date<br>- If start date and end date both are specified and if start date is later than end date,<br>  return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec<br>- If start Date and end date both are specified and if start date is older than what the Data Provider supports,<br>  then the Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec.<br>  Example: If today is 5/14/2024 and the DP supports 24 months, the start date should be 5/14/2022 and newer;<br>  it should not be 5/13/2022 or older<br>- If start date is specified but end date is not specified or vice versa;<br>  Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec<br>- If end date is today's date, the most recent transactions from the time the request is received will be returned |
| `status` | [`Array[RequestForPaymentStatus]`](../../doc/models/request-for-payment-status.md) | Query, Optional | One or more request for payment status enums to filter the payments being requested. Comma separated |
| `updated_since` | `String` | Query, Optional | Return items that have been created or updated since the nextUpdateId<br><br>**Constraints**: *Maximum Length*: `256` |
| `page_key` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Pagination can be implemented per provider's preference |
| `limit` | `Integer` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RequestForPaymentsEntity`](../../doc/models/request-for-payments-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

start_date = Date.iso8601('2021-07-15')

end_date = Date.iso8601('2021-07-15')

result = request_for_payments_controller.search_for_request_for_payments(
  x_fapi_interaction_id,
  fdx_api_actor_type: fdx_api_actor_type,
  fdx_api_data_recipient_id: fdx_api_data_recipient_id,
  start_date: start_date,
  end_date: end_date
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
    "nextPageKey": "next-page-123-xyz",
    "previousPageKey": "prev-page-456-abc",
    "totalElements": 10
  },
  "updates": {
    "nextUpdateId": "next-update-id-456-krl"
  },
  "links": {
    "next": {
      "href": "/payments?offset=next-page-123-xyz"
    },
    "prev": {
      "href": "/payments?offset=prev-page-456-abc"
    },
    "updates": {
      "href": "/payments?updatedSince=next-update-id-456-krl"
    }
  },
  "rfps": [
    {
      "rfpId": "REQUEST-FOR-PAYMENT-001",
      "accountId": "ACCOUNT-123",
      "amount": 150,
      "currencyCode": "USD",
      "payee": {
        "merchant": {
          "name": {
            "company": "Acme Utilities"
          },
          "address": {
            "line1": "123 Main St",
            "city": "San Francisco",
            "region": "CA",
            "postalCode": "94101",
            "country": "US"
          },
          "status": "ACTIVE"
        }
      },
      "dueDate": "2025-10-15",
      "status": "PENDING",
      "description": "October Utility Bill",
      "link": {
        "href": "/request-for-payments/REQUEST-FOR-PAYMENT-001",
        "rel": "self"
      }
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


# Get Request for Payment

Get the details for a request for payment

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_request_for_payment(x_fapi_interaction_id,
                            rfp_id,
                            fdx_api_actor_type: nil,
                            fdx_api_data_provider_id: nil,
                            fdx_api_data_recipient_id: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `rfp_id` | `String` | Template, Required | Request for payment identifier. Uniquely identifies a request for payment<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RequestForPaymentEntity`](../../doc/models/request-for-payment-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

rfp_id = 'rfpId8'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = request_for_payments_controller.get_request_for_payment(
  x_fapi_interaction_id,
  rfp_id,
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
  "rfpId": "REQUEST-FOR-PAYMENT-001",
  "accountId": "ACCOUNT-123",
  "amount": 150,
  "currencyCode": "USD",
  "payee": {
    "merchant": {
      "name": {
        "company": "Acme Utilities"
      },
      "address": {
        "line1": "123 Main St",
        "city": "San Francisco",
        "region": "CA",
        "postalCode": "94101",
        "country": "US"
      },
      "status": "ACTIVE"
    }
  },
  "dueDate": "2025-10-15",
  "status": "PENDING",
  "description": "October Utility Bill",
  "submittedTimestamp": "2025-10-07T13:55:00Z",
  "authorizedTimestamp": "2025-10-07T14:02:00Z",
  "paymentId": "payment-xyz-456"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Request for payment with provided ID was not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

