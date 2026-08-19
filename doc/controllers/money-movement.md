# Money Movement

```ruby
money_movement_controller = client.money_movement
```

## Class Name

`MoneyMovementController`

## Methods

* [Get Account Asset Transfer Networks](../../doc/controllers/money-movement.md#get-account-asset-transfer-networks)
* [Get Account Payment Networks](../../doc/controllers/money-movement.md#get-account-payment-networks)
* [Get Account Payment Network](../../doc/controllers/money-movement.md#get-account-payment-network)
* [Revoke Payment Network Id](../../doc/controllers/money-movement.md#revoke-payment-network-id)
* [Get Payment Network Lifecycle Events](../../doc/controllers/money-movement.md#get-payment-network-lifecycle-events)


# Get Account Asset Transfer Networks

...

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_account_asset_transfer_networks(x_fapi_interaction_id,
                                        account_id,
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
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_client_public_key` | `String` | Header, Optional | Public key for data provider to encrypt sensitive response data |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: Information required to facilitate asset transfer from this account. If Data Provider supports both types, callers should specify desired response via HTTP request header `Accept: application/json` or `Accept: application/jwt`

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`AssetTransferNetworkList1`](../../doc/models/asset-transfer-network-list-1.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

account_id = 'accountId0'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = money_movement_controller.get_account_asset_transfer_networks(
  x_fapi_interaction_id,
  account_id,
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
  "assetTransferNetworks": [
    {
      "identifier": "121000358",
      "identifierType": "ACCOUNT_NUMBER",
      "institutionName": "US Investments",
      "institutionId": "1234567890",
      "type": "US_ACATS",
      "jointAccount": true
    }
  ]
}
```


# Get Account Payment Networks

Get payment networks supported by the account

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_account_payment_networks(account_id,
                                 x_fapi_interaction_id,
                                 fdx_api_actor_type: nil,
                                 fdx_api_client_public_key: nil,
                                 fdx_api_data_provider_id: nil,
                                 fdx_api_data_recipient_id: nil,
                                 offset: nil,
                                 page_key: nil,
                                 limit: nil,
                                 bank_id_type: nil,
                                 payment_network_types: nil,
                                 identifier_types: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Template, Required | Account Identifier |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_client_public_key` | `String` | Header, Optional | Public key for data provider to encrypt sensitive response data |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `offset` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Deprecated in favor of PageKeyQuery, will be removed with a future major release |
| `page_key` | `Integer` | Query, Optional | Pagination for `/accounts/{accountId}/payment-network` is deprecated in v6.5 |
| `limit` | `Integer` | Query, Optional | Pagination for `/accounts/{accountId}/payment-network` is deprecated in v6.5 |
| `bank_id_type` | [`BankIdType`](../../doc/models/bank-id-type.md) | Query, Optional | Type of Bank ID or the Routing Number, if an international Bank Identifier Code (`BIC`) is needed for international payments. If omitted response should default to the appropriate domestic bank IDs of either `US_ABA_NUMBER` or `CA_ROUTING_NUMBER` depending upon institution |
| `payment_network_types` | [`Array[PaymentNetworkType]`](../../doc/models/payment-network-type.md) | Query, Optional | Comma separated list of payment network types being requested, if the account supports them, such as `US_ACH`, `US_CHECK`, `US_RTP`, `US_RTP_RFP`, etc. |
| `identifier_types` | [`Array[PaymentNetworkIdentifierType]`](../../doc/models/payment-network-identifier-type.md) | Query, Optional | Comma separated list of `identifier` types being requested, such as if a specific type is required for the requested `paymentNetworkTypes`. One or both of `ACCOUNT_NUMBER`, `TOKENIZED_ACCOUNT_NUMBER` |

## Response Type

**200**: Information required to execute a payment transaction against this account. If response contains `ACCOUNT_NUMBER` identifiers which are not masked this is sensitive data which should only be exchanged if encrypted. For detailed information on implementing encryption see the FDX CSDF API Security Model document's "Part 2 FDX Message Encryption" in the Security folder of the latest FDX Release download. If Data Provider supports both types, callers should specify desired response via HTTP request header `Accept: application/json` or `Accept: application/jwt`

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`AccountPaymentNetworks1`](../../doc/models/account-payment-networks-1.md).

## Example Usage

```ruby
account_id = 'accountId0'

x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = money_movement_controller.get_account_payment_networks(
  account_id,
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
  "paymentNetworks": [
    {
      "paymentNetworkId": "pymt-netwk-428a30",
      "bankId": "121000358",
      "bankIdType": "US_ABA_NUMBER",
      "identifier": "1234567890",
      "identifierType": "ACCOUNT_NUMBER",
      "type": "US_ACH",
      "status": "ACTIVE",
      "transferIn": true,
      "transferOut": true,
      "transferLimits": {
        "out": {
          "day": {
            "resetsOn": "2023-08-09T00:00:00.000Z",
            "transferMaxAmount": 10000,
            "transferRemainingAmount": 8356,
            "maxOccurrence": 6,
            "remainingOccurrence": 5
          },
          "month": {
            "resetsOn": "2023-09-01T00:00:00.000Z",
            "transferMaxAmount": 50000,
            "transferRemainingAmount": 35200
          },
          "transaction": {
            "transferMaxAmount": 5000,
            "transferRemainingAmount": 4990
          }
        }
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Account with id not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 422 | Unprocessable Entity | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Account Payment Network

Get the payment network(s) on this account for the `bankId` and account `identifier` pair identified by the paymentNetworkId

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_account_payment_network(account_id,
                                payment_network_id,
                                x_fapi_interaction_id,
                                fdx_api_actor_type: nil,
                                fdx_api_client_public_key: nil,
                                fdx_api_data_provider_id: nil,
                                fdx_api_data_recipient_id: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Template, Required | Account Identifier |
| `payment_network_id` | `String` | Template, Required | Payment network identifier for a bankId and account identifier pair, possibly used across multiple payment network types<br><br>**Constraints**: *Maximum Length*: `256` |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_client_public_key` | `String` | Header, Optional | Public key for data provider to encrypt sensitive response data |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: The details and status of the payment network(s) for this `paymentNetworkId`. If Data Provider supports both types, callers should specify desired response via HTTP request header `Accept: application/json` or `Accept: application/jwt`

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`AccountPaymentNetworks1`](../../doc/models/account-payment-networks-1.md).

## Example Usage

```ruby
account_id = 'accountId0'

payment_network_id = 'pymt-netwk-428a31'

x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = money_movement_controller.get_account_payment_network(
  account_id,
  payment_network_id,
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
  "paymentNetworks": [
    {
      "paymentNetworkId": "pymt-netwk-428a30",
      "bankId": "121000358",
      "bankIdType": "US_ABA_NUMBER",
      "identifier": "1234567890",
      "identifierType": "ACCOUNT_NUMBER",
      "type": "US_ACH",
      "status": "ACTIVE",
      "transferIn": true,
      "transferOut": true,
      "transferLimits": {
        "out": {
          "day": {
            "resetsOn": "2023-08-09T00:00:00.000Z",
            "transferMaxAmount": 10000,
            "transferRemainingAmount": 8356,
            "maxOccurrence": 6,
            "remainingOccurrence": 5
          },
          "month": {
            "resetsOn": "2023-09-01T00:00:00.000Z",
            "transferMaxAmount": 50000,
            "transferRemainingAmount": 35200
          },
          "transaction": {
            "transferMaxAmount": 5000,
            "transferRemainingAmount": 4990
          }
        }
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


# Revoke Payment Network Id

Revoke the payment network pair of `bankId` and account `identifier` identified by the paymentNetworkId across all its multiple payment network types. For example, a `TOKENIZED_ACCOUNT_NUMBER` thought to be compromised will be revoked across both US_ACH and US_RTP (assuming it was issued across both)

:information_source: **Note** This endpoint does not require authentication.

```ruby
def revoke_payment_network_id(account_id,
                              payment_network_id,
                              x_fapi_interaction_id,
                              body,
                              fdx_api_actor_type: nil,
                              fdx_api_client_public_key: nil,
                              fdx_api_data_provider_id: nil,
                              fdx_api_data_recipient_id: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Template, Required | Account Identifier |
| `payment_network_id` | `String` | Template, Required | Payment network identifier for a bankId and account identifier pair, possibly used across multiple payment network types<br><br>**Constraints**: *Maximum Length*: `256` |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `body` | [`RevocationRequestEntity`](../../doc/models/revocation-request-entity.md) | Body, Required | Reason and initiator of payment network identifier revocation request |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_client_public_key` | `String` | Header, Optional | Public key for data provider to encrypt sensitive response data |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**204**: No Content

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
account_id = 'accountId0'

payment_network_id = 'pymt-netwk-428a31'

x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

body = RevocationRequestEntity.new(
  reason: UpdateReason2::BUSINESS_RULE,
  initiator: PartyType2::DATA_ACCESS_PLATFORM
)

result = money_movement_controller.revoke_payment_network_id(
  account_id,
  payment_network_id,
  x_fapi_interaction_id,
  body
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
| 403 | Forbidden, server understands the request but refuses to authorize it | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Account with id not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 409 | Conflict with current state of target resource | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Payment Network Lifecycle Events

Retrieve revocation records of a payment network identifier pair of `bankId` and account `identifier`, possibly used across multiple payment network types

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_payment_network_lifecycle_events(account_id,
                                         payment_network_id,
                                         x_fapi_interaction_id,
                                         fdx_api_actor_type: nil,
                                         fdx_api_client_public_key: nil,
                                         fdx_api_data_provider_id: nil,
                                         fdx_api_data_recipient_id: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Template, Required | Account Identifier |
| `payment_network_id` | `String` | Template, Required | Payment network identifier for a bankId and account identifier pair, possibly used across multiple payment network types<br><br>**Constraints**: *Maximum Length*: `256` |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_client_public_key` | `String` | Header, Optional | Public key for data provider to encrypt sensitive response data |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: Ok

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PaymentNetworkLifecycleEventsEntity`](../../doc/models/payment-network-lifecycle-events-entity.md).

## Example Usage

```ruby
account_id = 'accountId0'

payment_network_id = 'pymt-netwk-428a31'

x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = money_movement_controller.get_payment_network_lifecycle_events(
  account_id,
  payment_network_id,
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
| 401 | Request lacks valid authentication credentials for the target resource | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Account with id not found | [`ErrorException`](../../doc/models/error-exception.md) |

