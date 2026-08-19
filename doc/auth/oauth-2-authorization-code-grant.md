
# OAuth 2 Authorization Code Grant



Documentation for accessing and setting credentials for OAuthFapi1Advanced.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| OAuthClientId | `String` | OAuth 2 Client ID | `oauth_client_id` |
| OAuthClientSecret | `String` | OAuth 2 Client Secret | `oauth_client_secret` |
| OAuthRedirectUri | `String` | OAuth 2 Redirection endpoint or Callback Uri | `oauth_redirect_uri` |
| OAuthToken | `OauthToken` | Object for storing information about the OAuth token | `oauth_token` |
| OAuthScopes | `Array[OauthScopeOauthFapi1Advanced]` | List of scopes that apply to the OAuth token | `oauth_scopes` |



**Note:** Auth credentials can be set using `OauthFapi1AdvancedCredentials` object, passed in as named parameter `oauth_fapi1_advanced_credentials` in the client initialization.

## Usage Example

### 1\. Client Initialization

You must initialize the client with *OAuth 2.0 Authorization Code Grant* credentials as shown in the following code snippet.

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
  )
)
```



Your application must obtain user authorization before it can execute an endpoint call in case this SDK chooses to use *OAuth 2.0 Authorization Code Grant*. This authorization includes the following steps

### 2\. Obtain user consent

To obtain user's consent, you must redirect the user to the authorization page.The `get_authorization_url` method creates the URL to the authorization page. You must have initialized the client with scopes for which you need permission to access.

```ruby
auth_url = client.oauth_fapi1_advanced.get_authorization_url
```

### 3\. Handle the OAuth server response

Once the user responds to the consent request, the OAuth 2.0 server responds to your application's access request by redirecting the user to the redirect URI specified set in `Configuration`.

If the user approves the request, the authorization code will be sent as the `code` query string:

```
https://example.com/oauth/callback?code=XXXXXXXXXXXXXXXXXXXXXXXXX
```

If the user does not approve the request, the response contains an `error` query string:

```
https://example.com/oauth/callback?error=access_denied
```

### 4\. Authorize the client using the code

After the server receives the code, it can exchange this for an *access token*. The access token is an object containing information for authorizing client requests and refreshing the token itself.

```ruby
begin
  token = client.oauth_fapi1_advanced.fetch_token
  # update the cloned configuration with the token
  oauth_fapi1_advanced_credentials = client.config.oauth_fapi1_advanced_credentials.clone_with(oauth_token: token)
  config = client.config.clone_with(oauth_fapi1_advanced_credentials: oauth_fapi1_advanced_credentials)
  # re-instantiate the client with updated configuration
  client = FdxV660Api::Client.new(config: config)
rescue OauthProviderException => ex
  # handle exception
rescue ApiException => ex
  # handle exception
end
```

### Scopes

Scopes enable your application to only request access to the resources it needs while enabling users to control the amount of access they grant to your application. Available scopes are defined in the [`OauthScopeOauthFapi1Advanced`](../../doc/models/oauth-scope-oauth-fapi-1-advanced.md) enumeration.

| Scope Name | Description |
|  --- | --- |
| `FDXACCOUNTBASICREAD` | Scope authorizing retrieval of account display name, masked account number, type, description |
| `FDXACCOUNTDETAILEDREAD` | Scope authorizing retrieval of account information. Includes data from "Basic" + account balances, credit limits, due dates, interest rates, rewards balances, recurrences |
| `FDXACCOUNTPAYMENTSREAD` | Deprecated and replaced with `fdx:paymentsupport:read` in FDX release V6.1.0, `fdx:accountpayments:read` will be removed with V7 release |
| `FDXBALANCESREAD` | Scope authorizing retrieval of account balances |
| `FDXBILLSREAD` | Scope authorizing retrieval of bill payments data |
| `FDXBILLSWRITE` | Scope authorizing creation of a new bill payment |
| `FDXCUSTOMERCONTACTREAD` | Scope authorizing retrieval of name, email, address, phone on file with this institution. Applies to both user and other account holders |
| `FDXCUSTOMERPERSONALREAD` | Scope authorizing retrieval of name, email, address, phone, DoB, tax ID, SSN on file with this institution |
| `FDXIMAGESREAD` | Scope authorizing retrieval of check/cheque and receipt images, which may include PII such as name, full account and routing number |
| `FDXINVESTMENTSREAD` | Scope authorizing retrieval of details about individual underlying investment positions |
| `FDXPAYMENTSUPPORTREAD` | Scope authorizing retrieval of full account number and payment network routing number |
| `FDXREWARDSREAD` | Scope authorizing retrieval of loyalty rewards programs, transactions and balances |
| `FDXSCHEDULEDPAYMENTSREAD` | Scope authorizing retrieval of details on future scheduled single or recurring payments |
| `FDXSCHEDULEDPAYMENTSWRITE` | Scope authorizing scheduling of new single or recurring payments |
| `FDXSOCIALSECURITYREAD` | Scope authorizing retrieval of social security or taxpayer identification numbers |
| `FDXSTATEMENTSREAD` | Scope authorizing retrieval of periodic PDF statement showing personal information, account and transaction details. May contain PII such as name, address |
| `FDXTAXREAD` | Scope authorizing retrieval of information reporting tax forms and data, including any PII such as name, address, tax ID and account number |
| `FDXTERMSCONDITIONSREAD` | Scope authorizing retrieval of account or rewards terms and conditions data and documents |
| `FDXTRANSACTIONSREAD` | Scope authorizing retrieval of historical and current transactions, transaction types, amounts, dates and descriptions |
| `FDXTRANSFERSREAD` | Scope authorizing retrieval of details on same-institution deposit account transfers |
| `FDXTRANSFERSWRITE` | Scope authorizing scheduling of new single or recurring same-institution deposit account transfers |
| `OFFLINE_ACCESS` | Scope authorizing the client to refresh `access_tokens` without user present |
| `OPENID` | Scope authorizing access to the user's identity details |

### Refreshing the token

An access token may expire after sometime. To extend its lifetime, you must refresh the token.

```ruby
if client.auth.token_expired?
  begin
    token = client.auth.refresh_token
    # Update the cloned configuration with the token
    oauth_fapi1_advanced_credentials = client.config.oauth_fapi1_advanced_credentials.clone_with(oauth_token: token)
    config = client.config.clone_with(oauth_fapi1_advanced_credentials: oauth_fapi1_advanced_credentials)
    # Re-instantiate the client with updated configuration
    client = Client.new(config: config)
  rescue OauthProviderException => ex
    # handle exception
  rescue ApiException => ex
    # handle exception
  end
end
```

If a token expires, an exception will be thrown before the next endpoint call requiring authentication.

### Storing an access token for reuse

It is recommended that you store the access token for reuse.

```ruby
# store token
save_token_to_database(client.config.oauth_fapi1_advanced_credentials.oauth_token)
```

### Creating a client from a stored token

To authorize a client using a stored access token, just set the access token in Configuration along with the other configuration parameters before creating the client:

```ruby
# load token later...
token = load_token_from_database

# Update the cloned configuration with the token
  oauth_fapi1_advanced_credentials = client.config.oauth_fapi1_advanced_credentials.clone_with(oauth_token: token)
config = client.config.clone_with(oauth_fapi1_advanced_credentials: oauth_fapi1_advanced_credentials)
# Re-instantiate the client with updated configuration
client = Client.new(config: config)
```

### Complete example



```ruby
require 'fdx_v660_api'

include FdxV660Api

# function for storing token to database
def save_token_to_database(token)
  # code to save the token to database
end

# function for loading token from database
def load_token_from_database
  # load token from database and return it (return nil if no token exists)
end

# create a new client
client = Client.new

# obtain access token, needed for client to be authorized
previous_token = load_token_from_database
if previous_token
  # restore previous access token and update the cloned configuration with the token
  oauth_fapi1_advanced_credentials = client.config.oauth_fapi1_advanced_credentials.clone_with(oauth_token: previous_token)
  config = client.config.clone_with(oauth_fapi1_advanced_credentials: oauth_fapi1_advanced_credentials)
  # re-instantiate the client with updated configuration
  client = FdxV660Api::Client.new(config: config)
else
  # redirect user to a page that handles authorization
end
```


