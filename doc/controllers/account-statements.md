# Account Statements

```ruby
account_statements_controller = client.account_statements
```

## Class Name

`AccountStatementsController`

## Methods

* [Search for Account Statements](../../doc/controllers/account-statements.md#search-for-account-statements)
* [Get Account Statement](../../doc/controllers/account-statements.md#get-account-statement)


# Search for Account Statements

Get account statements. Example: GET /accounts/{accountId}/statements?startTime=value1&endTime=value2

:information_source: **Note** This endpoint does not require authentication.

```ruby
def search_for_account_statements(x_fapi_interaction_id,
                                  account_id,
                                  fdx_api_actor_type: nil,
                                  fdx_api_data_provider_id: nil,
                                  fdx_api_data_recipient_id: nil,
                                  start_time: nil,
                                  end_time: nil,
                                  start_date: nil,
                                  end_date: nil,
                                  offset: nil,
                                  page_key: nil,
                                  limit: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `account_id` | `String` | Template, Required | Account Identifier |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `start_time` | `Date` | Query, Optional | Start time for use in retrieval of elements (ISO 8601). Will support filtering by time in a future major release. To support filtering by date only, see StartDateQuery |
| `end_time` | `Date` | Query, Optional | End time for use in retrieval of elements (ISO 8601). Will support filtering by time in a future major release. To support filtering by date only, see EndDateQuery |
| `start_date` | `Date` | Query, Optional | Start date for use in retrieval of elements (ISO 8601 format). Provider to define the date ranges and behaviors they will support. Example of defined behavior:<br><br>- Recipients need to either specify both start date and end date or neither.<br>  If both start date and end date are not specified; default provided.<br>  Default range: 7 Days of past data. (Today's date - 6 days both dates are inclusive)<br>- Recipient can specify the same start date and end date.<br>  The returned data will reflect transactions from that date<br>- If start date and end date both are specified and if start date is later than end date,<br>  return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec<br>- If start Date and end date both are specified and if start date is older than what the Data Provider supports,<br>  then the Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec.<br>  Example: If today is 5/14/2024 and the DP supports 24 months, the start date should be 5/14/2022 and newer;<br>  it should not be 5/13/2022 or older<br>- If start date is specified but end date is not specified or vice versa;<br>  Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec |
| `end_date` | `Date` | Query, Optional | End date for use in retrieval of elements (ISO 8601 format). Provider to define the date ranges and behaviors they will support. Example of defined behavior:<br><br>- Recipients need to either specify both start date and end date or neither.<br>  If both start date and end date are not specified; default provided.<br>  Default range: 7 Days of past data. (Today's date - 6 days both dates are inclusive)<br>- Recipient can specify the same start date and end date. The returned data will reflect transactions from that date<br>- If start date and end date both are specified and if start date is later than end date,<br>  return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec<br>- If start Date and end date both are specified and if start date is older than what the Data Provider supports,<br>  then the Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec.<br>  Example: If today is 5/14/2024 and the DP supports 24 months, the start date should be 5/14/2022 and newer;<br>  it should not be 5/13/2022 or older<br>- If start date is specified but end date is not specified or vice versa;<br>  Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec<br>- If end date is today's date, the most recent transactions from the time the request is received will be returned |
| `offset` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Deprecated in favor of PageKeyQuery, will be removed with a future major release |
| `page_key` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Pagination can be implemented per provider's preference |
| `limit` | `Integer` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

**200**: Paginated list of available statements

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`AnArrayOfStatements`](../../doc/models/an-array-of-statements.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

account_id = 'accountId0'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

start_time = Date.iso8601('2021-07-15')

end_time = Date.iso8601('2021-07-15')

start_date = Date.iso8601('2021-07-15')

end_date = Date.iso8601('2021-07-15')

result = account_statements_controller.search_for_account_statements(
  x_fapi_interaction_id,
  account_id,
  fdx_api_actor_type: fdx_api_actor_type,
  fdx_api_data_recipient_id: fdx_api_data_recipient_id,
  start_time: start_time,
  end_time: end_time,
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
    "nextPageKey": "2",
    "total": 3
  },
  "links": {
    "next": {
      "href": "/accounts/1111/statements?pageKey=2&limit=10"
    }
  },
  "statements": [
    {
      "accountId": "10001",
      "statementId": "40004"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Start or end date value is not in the ISO 8601 format | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Account with id not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Account Statement

Gets an account statement image file. Use [HTTP Accept request-header](https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html) to specify desired content types. See ContentTypes definition for typical values

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_account_statement(x_fapi_interaction_id,
                          account_id,
                          statement_id,
                          fdx_api_actor_type: nil,
                          fdx_api_client_public_key: nil,
                          fdx_api_data_provider_id: nil,
                          fdx_api_data_recipient_id: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `account_id` | `String` | Template, Required | Account Identifier |
| `statement_id` | `String` | Template, Required | Statement Identifier |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_client_public_key` | `String` | Header, Optional | Public key for data provider to encrypt sensitive response data |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: An image of an account statement. If Data Provider supports multiple types, callers should specify desired response type(s) via HTTP `Accept` request header

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`StatementEncodedEntity1`](../../doc/models/statement-encoded-entity-1.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

account_id = 'accountId0'

statement_id = 'statementId6'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = account_statements_controller.get_account_statement(
  x_fapi_interaction_id,
  account_id,
  statement_id,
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
  "accountId": "10001",
  "statementId": "40004",
  "imageType": "application/pdf",
  "image": "ewogImlzcyI6ICJodHRwOi8vc2VydmVyLmV4YW1wbGUuY29tIiwKICJzdWIiOiAiMjQ4Mjg5NzYxMDAxIiwKICJhdWQiOiAiczZCaGRSa3F0MyIsCiAibm9uY2UiOiAibi0wUzZfV3pBMk1qIiwKICJleHAiOiAxMzExMjgxOTcwLAogImlhdCI6IDEzMTEyODA5NzAKfQ"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Statement is processing and is not yet available | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | When account is present with no statements in it | [`ErrorException`](../../doc/models/error-exception.md) |
| 406 | Content Type not Supported | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

