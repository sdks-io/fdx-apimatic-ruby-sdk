# Recipients

Manage recipients

```ruby
recipients_controller = client.recipients
```

## Class Name

`RecipientsController`

## Methods

* [Create Recipient](../../doc/controllers/recipients.md#create-recipient)
* [Get Recipient](../../doc/controllers/recipients.md#get-recipient)
* [Update Recipient](../../doc/controllers/recipients.md#update-recipient)
* [Delete Recipient](../../doc/controllers/recipients.md#delete-recipient)
* [Get Registry Recipients](../../doc/controllers/recipients.md#get-registry-recipients)
* [Get Registry Recipient](../../doc/controllers/recipients.md#get-registry-recipient)


# Create Recipient

Request to Register Recipient by Creating a Recipient Record

```ruby
def create_recipient(x_fapi_interaction_id,
                     fdx_api_actor_type: nil,
                     fdx_api_data_provider_id: nil,
                     body: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `body` | [`RecipientRequest`](../../doc/models/recipient-request.md) | Body, Optional | - |

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RecipientProvider`](../../doc/models/recipient-provider.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

body = RecipientRequest.new(
  client_name: 'My Example Client',
  redirect_uris: [
    'https://partner.example/callback'
  ],
  description: 'Recipient Application servicing financial use case requiring permissioned data sharing',
  logo_uri: 'https://client.example.org/logo.png',
  client_uri: 'https://example.net/',
  contacts: [
    'support@example.net'
  ],
  scope: 'fdx:accountbasic:read fdx:transactions:read fdx:investments:read',
  duration_type: [
    ConsentDurationType::TIME_BOUND
  ],
  duration_period: 365,
  lookback_period: 365,
  registry_references: [
    RegistryReference.new(
      registered_entity_name: 'Official recipient name',
      registered_entity_id: '4HCHXIURY78NNH6JH',
      registry: Registry2::GLEIF
    )
  ],
  intermediaries: [
    Intermediary.new(
      name: 'Data Access Platform Name',
      description: 'Data Access Platform specializing in servicing permissioned data sharing for Data Recipients',
      uri: 'https://partner.example/',
      logo_uri: 'https://partner.example/logo.png',
      contacts: [
        'support@partner.com'
      ],
      registry_references: [
        RegistryReference.new(
          registered_entity_name: 'Data Access Platform listed company Name',
          registered_entity_id: 'JJH7776512TGMEJSG',
          registry: Registry2::FDX
        )
      ]
    ),
    Intermediary.new(
      name: 'Digital Service Provider Name',
      description: 'Digital Service Provider to the Recipient',
      uri: 'https://sub-partner-one.example/',
      logo_uri: 'https://sub-partner-one.example/logo.png',
      contacts: [
        'support@sub-partner-one.com'
      ],
      registry_references: [
        RegistryReference.new(
          registered_entity_name: 'Service Provider listed company Name',
          registered_entity_id: '9LUQNDG778LI9D1',
          registry: Registry2::GLEIF
        )
      ]
    )
  ]
)

result = recipients_controller.create_recipient(
  x_fapi_interaction_id,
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
  "client_id": "V8tvEkZWhDAdxSaKGUJZ",
  "client_secret": "SpsuwZIxnp8bBEhp5sk1EKiIKTZ4X4DKU",
  "grant_types": [
    "authorization_code",
    "refresh_token"
  ],
  "token_endpoint_auth_method": "private_key_jwt",
  "registration_client_uri": "https://server.example.com/register/V8tvEkZWhDAdxSaKGUJZ",
  "status": "Approved",
  "registration_access_token": "V8tvEkZWhDAdxSaKGUJZ",
  "client_name": "My Example Client",
  "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
  "redirect_uris": [
    "https://partner.example/callback"
  ],
  "logo_uri": "https://client.example.org/logo.png",
  "client_uri": "https://example.net/",
  "contacts": [
    "support@example.net"
  ],
  "scope": "fdx:accountbasic:read fdx:transactions:read fdx:investments:read",
  "duration_type": [
    "TIME_BOUND"
  ],
  "duration_period": 365,
  "lookback_period": 365,
  "registry_references": [
    {
      "registered_entity_name": "Official recipient name",
      "registered_entity_id": "4HCHXIURY78NNH6JH",
      "registry": "GLEIF"
    }
  ],
  "intermediaries": [
    {
      "name": "Data Access Platform Name",
      "description": "Data Access Platform specializing in servicing permissioned data sharing for Data Recipients",
      "uri": "https://partner.example/",
      "logo_uri": "https://partner.example/logo.png",
      "contacts": [
        "support@partner.com"
      ],
      "registry_references": [
        {
          "registered_entity_name": "Data Access Platform listed company Name",
          "registered_entity_id": "JJH7776512TGMEJSG",
          "registry": "FDX"
        }
      ]
    },
    {
      "name": "Digital Service Provider Name",
      "description": "Digital Service Provider to the Recipient",
      "uri": "https://sub-partner-one.example/",
      "logo_uri": "https://sub-partner-one.example/logo.png",
      "contacts": [
        "support@sub-partner-one.com"
      ],
      "registry_references": [
        {
          "registered_entity_name": "Service Provider listed company Name",
          "registered_entity_id": "9LUQNDG778LI9D1",
          "registry": "GLEIF"
        }
      ]
    }
  ]
}
```


# Get Recipient

Get data for a specific recipient identified by client_id

```ruby
def get_recipient(x_fapi_interaction_id,
                  client_id,
                  fdx_api_actor_type: nil,
                  fdx_api_data_provider_id: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `client_id` | `String` | Template, Required | Data Recipient identifier. Uniquely identifies DR, the authorized third party. Recipient identifier Client ID need not be paired with a Client Secret and can be used as an identifier only<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RecipientProvider`](../../doc/models/recipient-provider.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

client_id = 'client_id8'

fdx_api_actor_type = FdxApiActorType::BATCH

result = recipients_controller.get_recipient(
  x_fapi_interaction_id,
  client_id,
  fdx_api_actor_type: fdx_api_actor_type
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```


# Update Recipient

Update data for a specific recipient identified by client_id

```ruby
def update_recipient(x_fapi_interaction_id,
                     client_id,
                     fdx_api_actor_type: nil,
                     fdx_api_data_provider_id: nil,
                     body: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `client_id` | `String` | Template, Required | Data Recipient identifier. Uniquely identifies DR, the authorized third party. Recipient identifier Client ID need not be paired with a Client Secret and can be used as an identifier only<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `body` | [`RecipientRequest`](../../doc/models/recipient-request.md) | Body, Optional | - |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RecipientProvider`](../../doc/models/recipient-provider.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

client_id = 'client_id8'

body = RecipientRequest.new(
  client_name: 'My Example Client',
  redirect_uris: [
    'https://partner.example/callback'
  ],
  description: 'Recipient Application servicing financial use case requiring permissioned data sharing',
  logo_uri: 'https://client.example.org/logo.png',
  client_uri: 'https://example.net/',
  contacts: [
    'support@example.net'
  ],
  scope: 'fdx:accountbasic:read fdx:transactions:read fdx:investments:read',
  duration_type: [
    ConsentDurationType::TIME_BOUND
  ],
  duration_period: 365,
  lookback_period: 365,
  registry_references: [
    RegistryReference.new(
      registered_entity_name: 'Official recipient name',
      registered_entity_id: '4HCHXIURY78NNH6JH',
      registry: Registry2::GLEIF
    )
  ],
  intermediaries: [
    Intermediary.new(
      name: 'Data Access Platform Name',
      description: 'Data Access Platform specializing in servicing permissioned data sharing for Data Recipients',
      uri: 'https://partner.example/',
      logo_uri: 'https://partner.example/logo.png',
      contacts: [
        'support@partner.com'
      ],
      registry_references: [
        RegistryReference.new(
          registered_entity_name: 'Data Access Platform listed company Name',
          registered_entity_id: 'JJH7776512TGMEJSG',
          registry: Registry2::FDX
        )
      ]
    ),
    Intermediary.new(
      name: 'Digital Service Provider Name',
      description: 'Digital Service Provider to the Recipient',
      uri: 'https://sub-partner-one.example/',
      logo_uri: 'https://sub-partner-one.example/logo.png',
      contacts: [
        'support@sub-partner-one.com'
      ],
      registry_references: [
        RegistryReference.new(
          registered_entity_name: 'Service Provider listed company Name',
          registered_entity_id: '9LUQNDG778LI9D1',
          registry: Registry2::GLEIF
        )
      ]
    )
  ]
)

result = recipients_controller.update_recipient(
  x_fapi_interaction_id,
  client_id,
  body: body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```


# Delete Recipient

Delete data for a specific recipient identified by client_id

```ruby
def delete_recipient(x_fapi_interaction_id,
                     client_id,
                     fdx_api_actor_type: nil,
                     fdx_api_data_provider_id: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `client_id` | `String` | Template, Required | Data Recipient identifier. Uniquely identifies DR, the authorized third party. Recipient identifier Client ID need not be paired with a Client Secret and can be used as an identifier only<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**204**: No Content

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

client_id = 'client_id8'

fdx_api_actor_type = FdxApiActorType::BATCH

result = recipients_controller.delete_recipient(
  x_fapi_interaction_id,
  client_id,
  fdx_api_actor_type: fdx_api_actor_type
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```


# Get Registry Recipients

Get recipients

```ruby
def get_registry_recipients(x_fapi_interaction_id,
                            fdx_api_actor_type: nil,
                            fdx_api_data_provider_id: nil,
                            offset: nil,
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
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `offset` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Deprecated in favor of PageKeyQuery, will be removed with a future major release |
| `page_key` | `String` | Query, Optional | Opaque cursor used by the provider to send the next set of records. Pagination can be implemented per provider's preference |
| `limit` | `Integer` | Query, Optional | Number of elements that the consumer wishes to receive. Providers should implement reasonable default/maximum/minimum values based on their internal architecture and update their documentation accordingly |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RecipientRecordsAtEcosystemRegistry`](../../doc/models/recipient-records-at-ecosystem-registry.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

fdx_api_actor_type = FdxApiActorType::BATCH

result = recipients_controller.get_registry_recipients(
  x_fapi_interaction_id,
  fdx_api_actor_type: fdx_api_actor_type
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
    "nextPageKey": "nextpagekey",
    "previousPageKey": "prevpagekey",
    "total": 5000
  },
  "links": {
    "next": {
      "href": "/recipients?pageKey=nextpagekey"
    },
    "prev": {
      "href": "/recipients?pageKey=prevpagekey"
    }
  },
  "recipients": [
    {
      "recipient_id": "12345",
      "client_name": "My Example Client",
      "redirect_uris": [
        "https://partner.example/callback"
      ],
      "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
      "logo_uri": "https://client.example1.org/logo.png",
      "client_uri": "https://example1.net/",
      "contacts": [
        "support@example1.net"
      ],
      "scope": "fdx:accountbasic:read fdx:transactions:read fdx:investments:read",
      "duration_type": [
        "TIME_BOUND"
      ],
      "duration_period": 365,
      "lookback_period": 365,
      "registry_references": [
        {
          "registered_entity_name": "Official recipient name",
          "registered_entity_id": "4HCHXIURY78NNH6JH",
          "registry": "GLEIF"
        }
      ]
    },
    {
      "recipient_id": "23456",
      "client_name": "Another Example Client",
      "redirect_uris": [
        "https://partner.example/callback"
      ],
      "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
      "logo_uri": "https://client.example2.org/logo.png",
      "client_uri": "https://example2.net/",
      "contacts": [
        "support@example2.net"
      ],
      "scope": "fdx:accountbasic:read fdx:investments:read",
      "duration_type": [
        "TIME_BOUND"
      ],
      "duration_period": 365,
      "lookback_period": 365,
      "registry_references": [
        {
          "registered_entity_name": "Official recipient name",
          "registered_entity_id": "8XKSJGEU2465KSOGI",
          "registry": "GLEIF"
        }
      ]
    }
  ]
}
```


# Get Registry Recipient

Get a specific recipient

```ruby
def get_registry_recipient(x_fapi_interaction_id,
                           recipient_id,
                           fdx_api_actor_type: nil,
                           fdx_api_data_provider_id: nil)
```

## Authentication

This endpoint requires [OAuthFapi1Baseline](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `recipient_id` | `String` | Template, Required | Recipient Identifier. Uniquely identifies a Recipient<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RecipientRecordAtEcosystemRegistry`](../../doc/models/recipient-record-at-ecosystem-registry.md).

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

recipient_id = 'recipientId4'

fdx_api_actor_type = FdxApiActorType::BATCH

result = recipients_controller.get_registry_recipient(
  x_fapi_interaction_id,
  recipient_id,
  fdx_api_actor_type: fdx_api_actor_type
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
  "recipient_id": "12345",
  "client_name": "My Example Client",
  "redirect_uris": [
    "https://partner.example/callback"
  ],
  "description": "Recipient Application servicing financial use case requiring permissioned data sharing",
  "logo_uri": "https://client.example.org/logo.png",
  "client_uri": "https://example.net/",
  "contacts": [
    "support@example.net"
  ],
  "scope": "fdx:accountbasic:read fdx:transactions:read fdx:investments:read",
  "duration_type": [
    "TIME_BOUND"
  ],
  "duration_period": 365,
  "lookback_period": 365,
  "registry_references": [
    {
      "registered_entity_name": "Official recipient name",
      "registered_entity_id": "4HCHXIURY78NNH6JH",
      "registry": "GLEIF"
    }
  ]
}
```

