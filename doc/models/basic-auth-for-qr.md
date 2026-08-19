
# Basic Auth for Qr

Tax form credentials container for QR Code purposes

*This model accepts additional fields of type Object.*

## Structure

`BasicAuthForQr`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `basic_auth` | [`BasicAuthCredentials1`](../../doc/models/basic-auth-credentials-1.md) | Optional | The Basic Authentication credentials to retrieve a tax form |
| `version` | [`FdxVersion1`](../../doc/models/fdx-version-1.md) | Optional | [Financial Data Exchange (FDX)](https://financialdataexchange.org/) schema version number (e.g. "V5.0"). |
| `software_id` | `String` | Optional | The FDX registration ID of company or software generating this tax data |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
basic_auth_for_qr = BasicAuthForQr.new(
  basic_auth: BasicAuthCredentials1.new(
    tax_year: 2023,
    tax_form_type: TypeFormType1::TAX1099B,
    id: '00677560089990B1',
    passcode: 'PK2Z-0QP-L6EF'
  ),
  version: FdxVersion1::ENUM_V50,
  software_id: 'OakTreeSecurities'
)
```

