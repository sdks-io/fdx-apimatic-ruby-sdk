
# Basic Auth Credentials

Tax form credentials container for QR Code purposes

*This model accepts additional fields of type Object.*

## Structure

`BasicAuthCredentials`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tax_year` | `Integer` | Optional | Year for which taxes are being paid<br><br>**Constraints**: `>= 2018`, `<= 2050` |
| `tax_form_type` | [`TypeFormType1`](../../doc/models/type-form-type-1.md) | Optional | Enumerated name of the tax form entity e.g. "TaxW2" |
| `id` | `String` | Optional | Confidential and unique identifier of the tax form<br><br>**Constraints**: *Maximum Length*: `256` |
| `passcode` | `String` | Optional | Unique, randomized and restricted password for this document<br><br>**Constraints**: *Maximum Length*: `256` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
basic_auth_credentials = BasicAuthCredentials.new(
  tax_year: 2023,
  tax_form_type: TypeFormType1::TAX1041K1,
  id: 'id2',
  passcode: 'passcode6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

