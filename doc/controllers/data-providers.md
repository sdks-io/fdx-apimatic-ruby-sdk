# Data Providers

```ruby
data_providers_controller = client.data_providers
```

## Class Name

`DataProvidersController`

## Methods

* [Search for Data Providers](../../doc/controllers/data-providers.md#search-for-data-providers)
* [Get Data Provider](../../doc/controllers/data-providers.md#get-data-provider)


# Search for Data Providers

Search for data providers

```ruby
def search_for_data_providers(x_fapi_interaction_id,
                              fdx_api_actor_type: nil,
                              fdx_api_data_recipient_id: nil,
                              page_key: nil,
                              limit: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `page_key` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Pagination can be implemented per provider's preference |
| `limit` | `Integer` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`DataProviderRecordsAtEcosystemRegistry`](../../doc/models/data-provider-records-at-ecosystem-registry.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = data_providers_controller.search_for_data_providers(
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
    "nextPageKey": "nextPageKey",
    "previousPageKey": "previousPageKey",
    "total": 5000
  },
  "links": {
    "next": {
      "href": "/data-providers?pageKey=nextPageKey"
    },
    "prev": {
      "href": "/data-providers?pageKey=previousPageKey"
    }
  },
  "data_providers": [
    {
      "data_provider_id": "12345",
      "name": "Example Bank",
      "description": "Sample Financial Institution",
      "uri": "https://example.com/home.html",
      "contacts": [
        "support@example.com"
      ],
      "scope": "fdx:accountbasic:read fdx:transactions:read fdx:investments:read",
      "registry_references": [
        {
          "registered_entity_name": "Official data provider name",
          "registered_entity_id": "ABCDEFGHIJKLMNOPQ",
          "registry": "GLEIF"
        }
      ],
      "duration_type": [
        "TIME_BOUND"
      ],
      "duration_period": 365,
      "lookback_period": 365
    },
    {
      "data_provider_id": "23456",
      "name": "Another Example Bank",
      "description": "Sample Financial Institution",
      "uri": "https://another-example.com/home.html",
      "contacts": [
        "support@another-example.com"
      ],
      "scope": "fdx:accountbasic:read fdx:transactions:read fdx:investments:read",
      "registry_references": [
        {
          "registered_entity_name": "Official data provider name",
          "registered_entity_id": "ABCDEFGHIJKLMNOPQ",
          "registry": "GLEIF"
        }
      ],
      "duration_type": [
        "TIME_BOUND"
      ],
      "duration_period": 365,
      "lookback_period": 365
    }
  ]
}
```


# Get Data Provider

Get a specific data provider

```ruby
def get_data_provider(x_fapi_interaction_id,
                      data_provider_id,
                      fdx_api_actor_type: nil,
                      fdx_api_data_recipient_id: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `data_provider_id` | `String` | Template, Required | Data Provider Identifier. Uniquely identifies a Data Provider<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`DataProviderAtEcosystemRegistry`](../../doc/models/data-provider-at-ecosystem-registry.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

data_provider_id = 'dataProviderId0'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = data_providers_controller.get_data_provider(
  x_fapi_interaction_id,
  data_provider_id,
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
  "data_provider_id": "12345",
  "name": "Example Bank",
  "description": "Sample Financial Institution",
  "uri": "https://example.com/home.html",
  "contacts": [
    "support@example.com"
  ],
  "scope": "fdx:accountbasic:read fdx:transactions:read fdx:investments:read",
  "registry_references": [
    {
      "registered_entity_name": "Official data provider name",
      "registered_entity_id": "ABCDEFGHIJKLMNOPQ",
      "registry": "GLEIF"
    }
  ],
  "duration_type": [
    "TIME_BOUND"
  ],
  "duration_period": 365,
  "lookback_period": 365
}
```

