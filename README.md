
# Getting Started with FDX V6.6.0 API

## Introduction

Financial Data Exchange V6.6.0 API (Core, Consent, Customer, Event Notifications, Fraud, Meta, Money Movement, Payroll, Recipient Registration, Registry, Tax)

## Install the Package

Install the gem from the command line:

```bash
gem install fdx-apimatic-sdk -v 0.0.1
```

Or add the gem to your Gemfile and run `bundle`:

```ruby
gem 'fdx-apimatic-sdk', '0.0.1'
```

For additional gem details, see the [RubyGems page for the fdx-apimatic-sdk gem](https://rubygems.org/gems/fdx-apimatic-sdk/versions/0.0.1).

## IRB Console Usage

You can explore the SDK interactively using IRB in two ways

### 1. Use IRB with Installed Gem

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and type the following command to start the irb console.

```bash
irb
```

Now you can load the SDK in the IRB

```ruby
require 'fdx_v660_api'
include FdxV660Api
```

### 2. Use IRB within SDK

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and navigate to the root folder of SDK.

```
cd path/to/fdx_v660_api
```

Now you can start the preconfigured irb console by running the following command

```bash
ruby bin/console
```

**_Note:_** This automatically loads the SDK from lib/

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| connection | `Faraday::Connection` | The Faraday connection object passed by the SDK user for making requests |
| adapter | `Faraday::Adapter` | The Faraday adapter object passed by the SDK user for performing http requests |
| timeout | `Float` | The value to use for connection timeout. <br> **Default: 60** |
| max_retries | `Integer` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| retry_interval | `Float` | Pause in seconds between retries. <br> **Default: 1** |
| backoff_factor | `Float` | The amount to multiply each successive retry's interval amount by in order to provide backoff. <br> **Default: 2** |
| retry_statuses | `Array` | A list of HTTP statuses to retry. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array` | A list of HTTP methods to retry. <br> **Default: %i[get put]** |
| http_callback | `HttpCallBack` | The Http CallBack allows defining callables for pre and post API calls. |
| proxy_settings | [`ProxySettings`](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/logging-configuration.md) | The SDK logging configuration for API calls |
| oauth_fapi_1_advanced_credentials | [`OauthFapi1AdvancedCredentials`](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/auth/oauth-2-authorization-code-grant.md) | The credential object for OAuth 2 Authorization Code Grant |
| oauth_fapi_1_baseline_credentials | [`OauthFapi1BaselineCredentials`](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/auth/oauth-2-client-credentials-grant.md) | The credential object for OAuth 2 Client Credentials Grant |
| tax_basic_auth_credentials | [`TaxBasicAuthCredentials`](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/auth/basic-authentication.md) | The credential object for Basic Authentication |

The API client can be initialized as follows:

### Code-Based Client Initialization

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

### Environment-Based Client Initialization

```ruby
require 'fdx_v660_api'
include FdxV660Api

# Create client from environment
client = Client.from_env
```

See the [`Environment-Based Client Initialization`](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** Financial Data Exchange V6 API (Data Provider / FI host) |
| ENVIRONMENT2 | FDX Registry host |

## Authorization

This API uses the following authentication schemes.

* [`OAuthFapi1Advanced (OAuth 2 Authorization Code Grant)`](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/auth/oauth-2-authorization-code-grant.md)
* [`OAuthFapi1Baseline (OAuth 2 Client Credentials Grant)`](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/auth/oauth-2-client-credentials-grant.md)
* [`TaxBasicAuth (Basic Authentication)`](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/auth/basic-authentication.md)

## List of APIs

* [Account Information](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/account-information.md)
* [Account Statements](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/account-statements.md)
* [Account Transactions](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/account-transactions.md)
* [Money Movement](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/money-movement.md)
* [Personal Information](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/personal-information.md)
* [Reward Program Categories](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/reward-program-categories.md)
* [Reward Program Information](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/reward-program-information.md)
* [Terms and Conditions](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/terms-and-conditions.md)
* [User Consent](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/user-consent.md)
* [Event Notifications](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/event-notifications.md)
* [Fraud Notification](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/fraud-notification.md)
* [Internal Transfers](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/internal-transfers.md)
* [Payee Management](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/payee-management.md)
* [Payment Initiation Parties](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/payment-initiation-parties.md)
* [Recurring Payments](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/recurring-payments.md)
* [Request for Payments](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/request-for-payments.md)
* [Pay Stub Information](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/pay-stub-information.md)
* [Payroll Information](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/payroll-information.md)
* [Data Providers](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/data-providers.md)
* [Submit Tax Forms](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/submit-tax-forms.md)
* [Tax Forms](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/tax-forms.md)
* [Meta](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/meta.md)
* [Payments](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/payments.md)
* [Recipients](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/controllers/recipients.md)

## SDK Infrastructure

### Configuration

* [ProxySettings](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/proxy-settings.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/environment-based-client-initialization.md)
* [AbstractLogger](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/abstract-logger.md)
* [LoggingConfiguration](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/logging-configuration.md)
* [RequestLoggingConfiguration](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/request-logging-configuration.md)
* [ResponseLoggingConfiguration](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/response-logging-configuration.md)

### HTTP

* [HttpResponse](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/http-response.md)
* [HttpRequest](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/api-helper.md)
* [DateTimeHelper](https://www.github.com/sdks-io/fdx-apimatic-ruby-sdk/tree/0.0.1/doc/date-time-helper.md)

