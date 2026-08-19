# Account Information

```ruby
account_information_controller = client.account_information
```

## Class Name

`AccountInformationController`

## Methods

* [Search for Accounts](../../doc/controllers/account-information.md#search-for-accounts)
* [Get Account](../../doc/controllers/account-information.md#get-account)


# Search for Accounts

Return information for all of the customer's consented accounts or just those accounts identified in the `accountIds` request parameter. Use `ResultTypeQuery` parameter value of `lightweight` to retrieve minimal descriptive information and the `accountId` for each account. The `accountId` can then be used in the `getAccount` operation's path `/accounts/{accountId}` to retrieve full details about each account

:information_source: **Note** This endpoint does not require authentication.

```ruby
def search_for_accounts(x_fapi_interaction_id,
                        fdx_api_actor_type: nil,
                        fdx_api_client_public_key: nil,
                        fdx_api_data_provider_id: nil,
                        fdx_api_data_recipient_id: nil,
                        account_ids: nil,
                        start_time: nil,
                        end_time: nil,
                        start_date: nil,
                        end_date: nil,
                        result_type: ResultType::LIGHTWEIGHT,
                        offset: nil,
                        page_key: nil,
                        limit: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_client_public_key` | `String` | Header, Optional | Public key for data provider to encrypt sensitive response data |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `account_ids` | `Array[String]` | Query, Optional | Comma separated list of account ids |
| `start_time` | `Array[Date]` | Query, Optional | Start time for use in retrieval of transactions. Deprecated in v6.5, transactions fields were deprecated by RFCs 0309 and 0367 |
| `end_time` | `Array[Date]` | Query, Optional | End time for use in retrieval of transactions. Deprecated in v6.5, transactions fields were deprecated by RFCs 0309 and 0367 |
| `start_date` | `Date` | Query, Optional | Start date for use in retrieval of transactions. Deprecated in v6.5, transactions fields were deprecated by RFCs 0309 and 0367 |
| `end_date` | `Date` | Query, Optional | End date for use in retrieval of transactions. Deprecated in v6.5, transactions fields were deprecated by RFCs 0309 and 0367 |
| `result_type` | [`ResultType`](../../doc/models/result-type.md) | Query, Optional | Flag to indicate if you want a lightweight array of metadata (AccountDescriptor or Tax or Operations) or full item details (Account or a Tax subclass or Availability details). If set to 'lightweight', should only return the fields associated with the metadata entity. This field is not required, defaults to lightweight<br><br>**Default**: `ResultType::LIGHTWEIGHT` |
| `offset` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Deprecated in favor of PageKeyQuery, will be removed with a future major release |
| `page_key` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Pagination can be implemented per provider's preference |
| `limit` | `Integer` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

**200**: Array of accounts (AnnuityAccount, BuyNowPayLaterAccount, CommercialAccount, DepositAccount, DigitalWallet, InsuranceAccount, InvestmentAccount, LineOfCreditAccount or LoanAccount)

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`AccountsEntity`](../../doc/models/accounts-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

start_date = Date.iso8601('2021-07-15')

end_date = Date.iso8601('2021-07-15')

result_type = ResultType::LIGHTWEIGHT

result = account_information_controller.search_for_accounts(
  x_fapi_interaction_id,
  fdx_api_actor_type: fdx_api_actor_type,
  fdx_api_data_recipient_id: fdx_api_data_recipient_id,
  start_date: start_date,
  end_date: end_date,
  result_type: result_type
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
      "href": "/accounts?pageKey=2&limit=10"
    }
  },
  "accounts": [
    {
      "accountCategory": "DEPOSIT_ACCOUNT",
      "accountId": "10001",
      "nickname": "My Checking Acc XXXX3223",
      "status": "OPEN",
      "balanceAsOf": "2017-11-05T13:15:30.751Z",
      "currentBalance": 13300.35,
      "openingDayBalance": 500
    },
    {
      "accountCategory": "DEPOSIT_ACCOUNT",
      "accountId": "10002",
      "nickname": "My Checking Acc XXXX4443",
      "status": "OPEN",
      "balanceAsOf": "2017-11-05T13:15:30.751Z",
      "currentBalance": 332.22,
      "openingDayBalance": 100
    },
    {
      "accountCategory": "LOAN_ACCOUNT",
      "accountId": "20001",
      "nickname": "My Mortgage Acc XXXX9979",
      "status": "OPEN",
      "balanceAsOf": "2017-11-05T13:15:30.751Z",
      "principalBalance": 133000.35,
      "loanTerm": 30,
      "nextPaymentDate": "2017-12-01",
      "nextPaymentAmount": 2333.32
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


# Get Account

Retrieve full details about the account identified by `{accountId}` parameter

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_account(x_fapi_interaction_id,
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

**200**: This can be one of AnnuityAccount, BuyNowPayLaterAccount, CommercialAccount, DepositAccount, DigitalWallet, InsuranceAccount, InvestmentAccount, LineOfCreditAccount or LoanAccount

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type `AnnuityAccountEntity | BuyNowPayLaterAccountEntity | CommercialAccountEntity | DepositAccountEntity | DigitalWalletAccountEntity | InsuranceAccountEntity | InvestmentAccountEntity | LineOfCreditAccountEntity | LoanAccountEntity`.

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

account_id = 'accountId0'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = account_information_controller.get_account(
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Account with id not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

