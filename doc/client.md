
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| connection | `Faraday::Connection` | The Faraday connection object passed by the SDK user for making requests |
| adapter | `Faraday::Adapter` | The Faraday adapter object passed by the SDK user for performing http requests |
| timeout | `Float` | The value to use for connection timeout. <br> **Default: 60** |
| max_retries | `Integer` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| retry_interval | `Float` | Pause in seconds between retries. <br> **Default: 1** |
| backoff_factor | `Float` | The amount to multiply each successive retry's interval amount by in order to provide backoff. <br> **Default: 2** |
| retry_statuses | `Array` | A list of HTTP statuses to retry. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array` | A list of HTTP methods to retry. <br> **Default: %i[get put]** |
| http_callback | `HttpCallBack` | The Http CallBack allows defining callables for pre and post API calls. |
| proxy_settings | [`ProxySettings`](../doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](../doc/logging-configuration.md) | The SDK logging configuration for API calls |
| oauth_fapi_1_advanced_credentials | [`OauthFapi1AdvancedCredentials`](auth/oauth-2-authorization-code-grant.md) | The credential object for OAuth 2 Authorization Code Grant |
| oauth_fapi_1_baseline_credentials | [`OauthFapi1BaselineCredentials`](auth/oauth-2-client-credentials-grant.md) | The credential object for OAuth 2 Client Credentials Grant |
| tax_basic_auth_credentials | [`TaxBasicAuthCredentials`](auth/basic-authentication.md) | The credential object for Basic Authentication |

The API client can be initialized as follows:

## Code-Based Client Initialization

```ruby
require 'fdx_v660_api'
include FdxV660Api

client = Client.new(
  oauth_fapi1_advanced_credentials: OauthFapi1AdvancedCredentials.new(
    oauth_client_id: 'OAuthClientId',
    oauth_client_secret: 'OAuthClientSecret',
    oauth_redirect_uri: 'OAuthRedirectUri',
    oauth_scopes: [
      OauthScopeOauthFapi1Advanced::FDXACCOUNTBASICREAD,
      OauthScopeOauthFapi1Advanced::FDXACCOUNTDETAILEDREAD
    ]
  ),
  oauth_fapi1_baseline_credentials: OauthFapi1BaselineCredentials.new(
    oauth_client_id: 'OAuthClientId',
    oauth_client_secret: 'OAuthClientSecret',
    oauth_scopes: [
      OauthScopeOauthFapi1Baseline::FDXNOTIFICATIONSPUBLISH,
      OauthScopeOauthFapi1Baseline::FDXNOTIFICATIONSSUBSCRIBE
    ]
  ),
  tax_basic_auth_credentials: TaxBasicAuthCredentials.new(
    username: 'Username',
    password: 'Password'
  ),
  environment: Environment::PRODUCTION,
  logging_configuration: LoggingConfiguration.new(
    log_level: Logger::INFO,
    request_logging_config: RequestLoggingConfiguration.new(
      log_body: true
    ),
    response_logging_config: ResponseLoggingConfiguration.new(
      log_headers: true
    )
  )
)
```

## Environment-Based Client Initialization

```ruby
require 'fdx_v660_api'
include FdxV660Api

# Create client from environment
client = Client.from_env
```

See the [`Environment-Based Client Initialization`](../doc/environment-based-client-initialization.md) section for details.

## FDX V6.6.0 API Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| account_information | Gets AccountInformationController |
| account_statements | Gets AccountStatementsController |
| account_transactions | Gets AccountTransactionsController |
| money_movement | Gets MoneyMovementController |
| personal_information | Gets PersonalInformationController |
| reward_program_categories | Gets RewardProgramCategoriesController |
| reward_program_information | Gets RewardProgramInformationController |
| terms_and_conditions | Gets TermsAndConditionsController |
| user_consent | Gets UserConsentController |
| event_notifications | Gets EventNotificationsController |
| fraud_notification | Gets FraudNotificationController |
| meta | Gets MetaController |
| internal_transfers | Gets InternalTransfersController |
| payee_management | Gets PayeeManagementController |
| payment_initiation_parties | Gets PaymentInitiationPartiesController |
| payments | Gets PaymentsController |
| recurring_payments | Gets RecurringPaymentsController |
| request_for_payments | Gets RequestForPaymentsController |
| pay_stub_information | Gets PayStubInformationController |
| payroll_information | Gets PayrollInformationController |
| recipients | Gets RecipientsController |
| data_providers | Gets DataProvidersController |
| submit_tax_forms | Gets SubmitTaxFormsController |
| tax_forms | Gets TaxFormsController |
| oauth_authorization | Gets OauthAuthorizationController |

