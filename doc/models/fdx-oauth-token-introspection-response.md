
# Fdx Oauth Token Introspection Response

FDX-extended response enabling transport of ConsentGrant details

*This model accepts additional fields of type Object.*

## Structure

`FdxOauthTokenIntrospectionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `active` | `TrueClass \| FalseClass` | Required | Flag indicating whether `ConsentGrant` is active |
| `iss` | `String` | Required | Identifies the relevant Consent party (Data Provider) |
| `sub` | `String` | Required | Identifies the relevant End User using `customerId`<br><br>**Constraints**: *Maximum Length*: `256` |
| `aud` | `String` | Required | Identifies the relevant Consent party (Data Recipient) |
| `exp` | `Float` | Required | Expiration time of the token, formatted as NumericDate as defined by [JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519#section-2) |
| `iat` | `Float` | Optional | Issuance time of the token, formatted as NumericDate as defined by [JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519#section-2) |
| `nbf` | `Float` | Optional | Not-before time of the token, formatted as NumericDate as defined by [JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519#section-2) |
| `jti` | `String` | Optional | Unique identifier for the token |
| `client_id` | `String` | Optional | Identifies the relevant OAuth Client if not the same entity as the audience (intermediary) |
| `scope` | `String` | Required | Space-delimited array of scopes from `FdxOauthScope` plus `openid` and/or `offline_access`. Other (private) scopes may be also included. |
| `fdx_consent_id` | `String` | Required | Space-delimited array of FDX consentIds as `#/components/schemas/ConsentId` an empty array is acceptable and may be necessary in some implementations |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
fdx_oauth_token_introspection_response = FdxOauthTokenIntrospectionResponse.new(
  active: false,
  iss: 'iss4',
  sub: 'sub0',
  aud: 'aud4',
  exp: 111.52,
  scope: 'scope6',
  fdx_consent_id: 'fdxConsentId4',
  iat: 30.02,
  nbf: 120.26,
  jti: 'jti8',
  client_id: 'client_id8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

