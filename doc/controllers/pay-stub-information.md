# Pay Stub Information

```ruby
pay_stub_information_controller = client.pay_stub_information
```

## Class Name

`PayStubInformationController`

## Methods

* [Get Paystubs](../../doc/controllers/pay-stub-information.md#get-paystubs)
* [Get Paystub](../../doc/controllers/pay-stub-information.md#get-paystub)


# Get Paystubs

Search for and retrieve the employee's latest paystubs

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_paystubs(x_fapi_interaction_id,
                 fdx_api_actor_type: nil,
                 fdx_api_client_public_key: nil,
                 fdx_api_data_provider_id: nil,
                 fdx_api_data_recipient_id: nil,
                 start_date: nil,
                 end_date: nil,
                 page_key: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_client_public_key` | `String` | Header, Optional | Public key for data provider to encrypt sensitive response data |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `start_date` | `Date` | Query, Optional | Start date for use in retrieval of elements (ISO 8601 format). Provider to define the date ranges and behaviors they will support. Example of defined behavior:<br><br>- Recipients need to either specify both start date and end date or neither.<br>  If both start date and end date are not specified; default provided.<br>  Default range: 7 Days of past data. (Today's date - 6 days both dates are inclusive)<br>- Recipient can specify the same start date and end date.<br>  The returned data will reflect transactions from that date<br>- If start date and end date both are specified and if start date is later than end date,<br>  return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec<br>- If start Date and end date both are specified and if start date is older than what the Data Provider supports,<br>  then the Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec.<br>  Example: If today is 5/14/2024 and the DP supports 24 months, the start date should be 5/14/2022 and newer;<br>  it should not be 5/13/2022 or older<br>- If start date is specified but end date is not specified or vice versa;<br>  Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec |
| `end_date` | `Date` | Query, Optional | End date for use in retrieval of elements (ISO 8601 format). Provider to define the date ranges and behaviors they will support. Example of defined behavior:<br><br>- Recipients need to either specify both start date and end date or neither.<br>  If both start date and end date are not specified; default provided.<br>  Default range: 7 Days of past data. (Today's date - 6 days both dates are inclusive)<br>- Recipient can specify the same start date and end date. The returned data will reflect transactions from that date<br>- If start date and end date both are specified and if start date is later than end date,<br>  return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec<br>- If start Date and end date both are specified and if start date is older than what the Data Provider supports,<br>  then the Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec.<br>  Example: If today is 5/14/2024 and the DP supports 24 months, the start date should be 5/14/2022 and newer;<br>  it should not be 5/13/2022 or older<br>- If start date is specified but end date is not specified or vice versa;<br>  Data Provider should return 'invalid date range' error code: 703, HTTPS 400 per the FDX spec<br>- If end date is today's date, the most recent transactions from the time the request is received will be returned |
| `page_key` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Pagination can be implemented per provider's preference |

## Response Type

**200**: List of paystubs retrieved. If Data Provider supports both types, callers should specify desired response via HTTP request header `Accept: application/json` or `Accept: application/jwt`

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PaystubListEntity1`](../../doc/models/paystub-list-entity-1.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

start_date = Date.iso8601('2021-07-15')

end_date = Date.iso8601('2021-07-15')

result = pay_stub_information_controller.get_paystubs(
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Input sent by client does not satisfy API specification | [`ErrorException`](../../doc/models/error-exception.md) |
| 401 | Request lacks valid authentication credentials for the target resource | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Data not found for request parameters | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Paystub

Retrieve the employee's specified paystub as a Base64 PDF file

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_paystub(paystub_id,
                x_fapi_interaction_id,
                fdx_api_actor_type: nil,
                fdx_api_client_public_key: nil,
                fdx_api_data_provider_id: nil,
                fdx_api_data_recipient_id: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paystub_id` | `String` | Template, Required | The specific paystub ID to retrieve. This can be any ID which the data provider creates specific to the consenting person's paystub, perhaps simply the pay date as a string optionally followed by a sequence number: "2024-09-30-01". Need only be unique within the current employee's consent / token, according to data provider's preference<br><br>**Constraints**: *Maximum Length*: `256` |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_client_public_key` | `String` | Header, Optional | Public key for data provider to encrypt sensitive response data |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: The specific paystub PDF file. If Data Provider supports both types, callers should specify desired response via HTTP request header `Accept: application/json` or `Accept: application/jwt`

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PaystubEntity2`](../../doc/models/paystub-entity-2.md).

## Example Usage

```ruby
paystub_id = 'paystubId6'

x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = pay_stub_information_controller.get_paystub(
  paystub_id,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Required input data not sent | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Pay Stub with provided ID was not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

