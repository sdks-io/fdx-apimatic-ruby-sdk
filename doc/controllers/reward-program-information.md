# Reward Program Information

```ruby
reward_program_information_controller = client.reward_program_information
```

## Class Name

`RewardProgramInformationController`

## Methods

* [Search Reward Programs](../../doc/controllers/reward-program-information.md#search-reward-programs)
* [Get Reward Program](../../doc/controllers/reward-program-information.md#get-reward-program)


# Search Reward Programs

Query all reward programs

:information_source: **Note** This endpoint does not require authentication.

```ruby
def search_reward_programs(x_fapi_interaction_id,
                           fdx_api_actor_type: nil,
                           fdx_api_data_provider_id: nil,
                           fdx_api_data_recipient_id: nil,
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
| `offset` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Deprecated in favor of PageKeyQuery, will be removed with a future major release |
| `page_key` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Pagination can be implemented per provider's preference |
| `limit` | `Integer` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

**200**: Data describing reward programs associated with accounts

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RewardProgramsEntity`](../../doc/models/reward-programs-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = reward_program_information_controller.search_reward_programs(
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
  "rewardPrograms": [
    {
      "programName": "Marriott Bonvoy",
      "rewardProgramId": "4FRCCQvGW0GZEMtsOQWlkQ",
      "programUrl": "https://www.marriott.com/loyalty.mi",
      "memberships": [
        {
          "accountId": "af0f8e58-9649-4c29-bab2-0295d522cd6f",
          "businessOrConsumer": "CONSUMER",
          "customerId": "kBA5C3d7cBK9DuRngsQRwt6Ydo80bjYDR7n4O5yCKshizuS7hOZJ4cAevBne",
          "memberId": "5ee28848b4f242a6b7a41e0daa03a824",
          "memberNumber": "1783949940",
          "memberTier": "Gold",
          "balances": [
            {
              "name": "Points",
              "type": "POINTS",
              "balance": 900,
              "accruedYtd": 1000,
              "redeemedYtd": 200,
              "qualifying": false
            },
            {
              "name": "Promotional",
              "type": "POINTS",
              "balance": 900,
              "accruedYtd": 1000,
              "redeemedYtd": 200,
              "qualifying": false
            }
          ]
        }
      ]
    },
    {
      "programName": "United MileagePlus®",
      "rewardProgramId": "GY4cHWCPxkqgkY61h4BKdQ",
      "programUrl": "https://www.united.com/en/us/fly/mileageplus.html",
      "memberships": [
        {
          "accountId": "b4ef4572-452d-41bd-9d2d-1b29dafe63f0",
          "businessOrConsumer": "BUSINESS",
          "customerId": "kBA5C3d7cBK9DuRngsQRwt6Ydo80bjYDR7n4O5yCKshizuS7hOZJ4cAevBne",
          "memberId": "b6b319dd3e2c4592847ad6ee32d518bc",
          "memberNumber": "9394970669",
          "balances": [
            {
              "name": "Miles",
              "type": "MILES",
              "balance": 900,
              "accruedYtd": 1000,
              "redeemedYtd": 200,
              "qualifying": false
            }
          ]
        }
      ]
    },
    {
      "programName": "Starbucks Rewards",
      "rewardProgramId": "iqOtPUEYb0Go6SCL8As4fQ",
      "programUrl": "https://www.starbucks.com/rewards",
      "memberships": [
        {
          "accountId": "89cf3262-ff38-4f6a-afbc-aafc50cac751",
          "businessOrConsumer": "CONSUMER",
          "customerId": "kBA5C3d7cBK9DuRngsQRwt6Ydo80bjYDR7n4O5yCKshizuS7hOZJ4cAevBne",
          "memberId": "95c1aeacd85e4783950a9c2d6e76efa9",
          "memberNumber": "7417973194",
          "balances": [
            {
              "name": "Stars",
              "type": "POINTS",
              "balance": 900,
              "accruedYtd": 1000,
              "redeemedYtd": 200,
              "qualifying": false
            }
          ]
        }
      ]
    }
  ]
}
```


# Get Reward Program

Get a specific reward program

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_reward_program(x_fapi_interaction_id,
                       reward_program_id,
                       fdx_api_actor_type: nil,
                       fdx_api_data_provider_id: nil,
                       fdx_api_data_recipient_id: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `reward_program_id` | `String` | Template, Required | Reward Program Identifier |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: Data describing reward programs associated with accounts

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RewardProgramEntity`](../../doc/models/reward-program-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

reward_program_id = 'rewardProgramId6'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = reward_program_information_controller.get_reward_program(
  x_fapi_interaction_id,
  reward_program_id,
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
  "programName": "Discover Cashback Bonus",
  "rewardProgramId": "ywX9ME0FXUa6Mtj0xkOgtA",
  "programUrl": "https://www.discover.com/credit-cards/cashback-bonus/",
  "memberships": [
    {
      "accountId": "af0f8e58-9649-4c29-bab2-0295d522cd6f",
      "businessOrConsumer": "CONSUMER",
      "customerId": "kBA5C3d7cBK9DuRngsQRwt6Ydo80bjYDR7n4O5yCKshizuS7hOZJ4cAevBne",
      "memberId": "b0a853a278804e1694d3104709cbfb58",
      "memberNumber": "6137299224",
      "memberTier": "Gold",
      "balances": [
        {
          "name": "Cashback",
          "type": "CASHBACK",
          "balance": 101.95,
          "accruedYtd": 4500.1,
          "redeemedYtd": 234.45,
          "qualifying": false
        },
        {
          "name": "Cashback Match",
          "type": "CASHBACK",
          "balance": 401.95,
          "accruedYtd": 500.1,
          "redeemedYtd": 134.45,
          "qualifying": false
        }
      ]
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Reward program Id not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

