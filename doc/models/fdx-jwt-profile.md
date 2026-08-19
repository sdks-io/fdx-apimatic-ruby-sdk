
# Fdx Jwt Profile

FDX-extended JWT Profile enabling transport of ConsentGrant details in OAuth `access_token`. Claim names and values are compliant with IETF specification for [JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)

*This model accepts additional fields of type Object.*

## Structure

`FdxJwtProfile`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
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
fdx_jwt_profile = FdxJwtProfile.new(
  iss: 'iss8',
  sub: 'sub4',
  aud: 'aud8',
  exp: 73.08,
  scope: 'scope2',
  fdx_consent_id: 'fdxConsentId8',
  iat: 68.46,
  nbf: 158.7,
  jti: 'jti2',
  client_id: 'client_id2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

