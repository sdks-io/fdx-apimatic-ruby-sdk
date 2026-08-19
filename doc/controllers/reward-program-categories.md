# Reward Program Categories

```ruby
reward_program_categories_controller = client.reward_program_categories
```

## Class Name

`RewardProgramCategoriesController`


# Get Reward Program Categories

Get reward categories

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_reward_program_categories(x_fapi_interaction_id,
                                  reward_program_id,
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
| `reward_program_id` | `String` | Template, Required | Reward Program Identifier |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `offset` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Deprecated in favor of PageKeyQuery, will be removed with a future major release |
| `page_key` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Pagination can be implemented per provider's preference |
| `limit` | `Integer` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

**200**: Data describing a reward program's categories

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RewardCategoriesEntity`](../../doc/models/reward-categories-entity.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

reward_program_id = 'rewardProgramId6'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = reward_program_categories_controller.get_reward_program_categories(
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
  "categories": [
    {
      "categoryName": "Amusement Park",
      "categoryId": 100,
      "multiplier": 1,
      "description": "The Amusement Park category, including zoos, circuses and aquariums, covers establishments that operate parks or carnivals and offer mechanical rides and games and/or live animal shows."
    },
    {
      "categoryName": "Dining/Restaurant",
      "categoryId": 101,
      "multiplier": 2,
      "description": "Merchants in the Dining/Restaurant category range from fast food restaurants to fine dining establishments. They fall into the Dining category if they primarily prepare food and drinks for immediate consumption on the premises or for take-out. Dining merchants include bars, cocktail lounges, nightclubs, taverns and fast-food restaurants. Some merchants that sell food and drinks are located within larger establishments that sell other goods and services and may not be not included in this category. For example a department store or hotel restaurant, theme park cafes or discount store food counter would not be categorized under Dining."
    },
    {
      "categoryName": "Entertainment",
      "categoryId": 102,
      "multiplier": 2,
      "description": "Entertainment includes purchases made at sports promoters, movie theaters, theatrical promoters, amusement parks, tourist attractions, record stores and video rentals."
    },
    {
      "categoryName": "Hotels",
      "categoryId": 103,
      "multiplier": 5,
      "description": "Hotels include businesses that provide sleeping or meeting room accommodations. Some goods and services that appear on a hotel bill are included. Often restaurants in hotels are categorized as a hotel purchase."
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Request is invalid | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

