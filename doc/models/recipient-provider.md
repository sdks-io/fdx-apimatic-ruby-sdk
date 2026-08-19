
# Recipient Provider

Record of Recipient at the Provider. Properties in this structure use 'snake_case' names to match the properties in [IETF RFC 7591](https://datatracker.ietf.org/doc/rfc7591/)

*This model accepts additional fields of type Object.*

## Structure

`RecipientProvider`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dap_client_id` | `String` | Optional | Data Access Platform's client_id. If this field is populated, then return the Data Recipient's identifier client_id, not a client_id and client_secret |
| `client_name` | `String` | Required | The Data Recipient or Data Recipient Application name displayed by Data Provider during the consent Flow as well as in the Consent Dashboard<br><br>**Constraints**: *Maximum Length*: `256` |
| `description` | `String` | Optional | A short description of the Data Recipient application |
| `redirect_uris` | `Array[String]` | Required | An array of eligible Redirect URI targets |
| `logo_uri` | `String` | Optional | Data Recipient Logo URL location |
| `client_uri` | `String` | Optional | The URI which provides additional information about the Data Recipient |
| `contacts` | `Array[String]` | Optional | Array of strings representing ways to contact individuals responsible for the Data Recipient application |
| `scope` | `String` | Optional | String containing a space-separated list of scope values. Applicable FDX scopes are defined in OauthScope and FdxOauthScope enumerations. Prior use of DataCluster enumeration for scopes is deprecated with release V6.3 |
| `duration_type` | [`Array[ConsentDurationType]`](../../doc/models/consent-duration-type.md) | Optional | The duration of consent for the Data Recipient consumers |
| `duration_period` | `Integer` | Optional | The maximum consent duration in days for duration_type TIME_BOUND for the Data Recipient, effective from the date of consent |
| `lookback_period` | `Integer` | Optional | The maximum number of days allowed for Data Recipient to obtain in transaction history, effective from the current date |
| `registry_references` | [`Array[RegistryReference]`](../../doc/models/registry-reference.md) | Optional | An array of external registries containing registered entity name, registered entity id and registry fields for the registries where the data recipient is registered |
| `intermediaries` | [`Array[Intermediary]`](../../doc/models/intermediary.md) | Optional | An array of the intermediaries for this data recipient |
| `client_id` | `String` | Required | OAuth 2.0 client identifier. Unique ID representing Data Recipient and Identity Chain combination. Returned without client_secret for DRs registered by a Data Access Platform (DAP) which will be making all API calls on the DR's behalf |
| `client_secret` | `String` | Optional | OAuth 2.0 client secret string for a Data Recipient that will be calling data APIs directly. This value is only returned when the DR is not registered by a DAP and will operate independently. If the DR is registered by a DAP, this field will be omitted |
| `grant_types` | `Array[String]` | Required | Array of OAuth 2.0 grants made available to the Data Recipient |
| `token_endpoint_auth_method` | `String` | Required | Requested Authentication method for Authorization Server |
| `registration_client_uri` | `String` | Optional | Fully qualified URI for subsequent DCR calls (GET, PUT, DELETE) for managing the Data Recipient registration |
| `status` | `String` | Required | Status of Recipient created through dynamic client registration |
| `registration_access_token` | `String` | Optional | String containing a unique DCR access token to be used in subsequent operations to manage the Data Recipient |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recipient_provider = RecipientProvider.new(
  client_name: 'client_name8',
  redirect_uris: [
    'redirect_uris1',
    'redirect_uris2',
    'redirect_uris3'
  ],
  client_id: 'client_id0',
  grant_types: [
    'grant_types9'
  ],
  token_endpoint_auth_method: 'token_endpoint_auth_method0',
  status: 'status0',
  dap_client_id: 'dap_client_id0',
  description: 'description2',
  logo_uri: 'logo_uri4',
  client_uri: 'client_uri6',
  contacts: [
    'contacts5',
    'contacts6',
    'contacts7'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

