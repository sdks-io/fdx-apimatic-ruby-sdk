# Tax Forms

```ruby
tax_forms_controller = client.tax_forms
```

## Class Name

`TaxFormsController`

## Methods

* [Search for Tax Forms](../../doc/controllers/tax-forms.md#search-for-tax-forms)
* [Get Tax Form](../../doc/controllers/tax-forms.md#get-tax-form)


# Search for Tax Forms

Get the full lists of tax document data and tax form images available for a specific year for the current authorized customer

```ruby
def search_for_tax_forms(authorization,
                         x_fapi_interaction_id,
                         accept,
                         fdx_api_actor_type: nil,
                         fdx_api_data_provider_id: nil,
                         fdx_api_data_recipient_id: nil,
                         account_id: nil,
                         tax_year: nil,
                         tax_forms: nil,
                         tax_data_type: nil,
                         result_type: ResultType::LIGHTWEIGHT)
```

## Authentication

This endpoint requires [TaxBasicAuth](../../doc/auth/basic-authentication.md) **OR** [OAuthFapi1Advanced](../../doc/auth/oauth-2-authorization-code-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization` | `String` | Header, Required | The [Authorization HTTP request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) provides credentials to allow access to a protected resources |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `accept` | `String` | Header, Required | Use the [Accept HTTP request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept) to indicate one or more content types to request for the search result response. Use `application/json` to request data, `application/pdf`, `application/zip` or `image/*` MIME-types to request images. In comma-separated array format using values typically from './fdxapi.components.yaml#/components/schemas/ContentTypes' enumeration. Use in combination with TaxDataTypeQuery parameter to request `application/json` responses in 'JSON' or 'BASE64_PDF' format for tax form data |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `account_id` | `String` | Query, Optional | Account Identifier for use in searching or authorization. Optional |
| `tax_year` | `Integer` | Query, Optional | Tax year in which to search for tax forms. Optional<br><br>**Constraints**: `>= 2018`, `<= 2050` |
| `tax_forms` | [`Array[TypeFormType]`](../../doc/models/type-form-type.md) | Query, Optional | One or more tax form type enums for the specific documents being requested. Comma separated |
| `tax_data_type` | [`TypeDataType`](../../doc/models/type-data-type.md) | Query, Optional | Use taxDataType to request `application/json` tax form data response in 'JSON' or 'BASE64_PDF' format. Omit if either format is acceptable. Used in combination with AcceptHeader requesting `application/json` response |
| `result_type` | [`ResultType`](../../doc/models/result-type.md) | Query, Optional | Flag to indicate if you want a lightweight array of metadata (AccountDescriptor or Tax or Operations) or full item details (Account or a Tax subclass or Availability details). If set to 'lightweight', should only return the fields associated with the metadata entity. This field is not required, defaults to lightweight<br><br>**Default**: `ResultType::LIGHTWEIGHT` |

## Requires scope

### OAuthFapi1Advanced

`fdx:tax:read`

## Response Type

**200**: Array of all the tax document data and tax form images available for the customer matching search criteria

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`TaxStatementList`](../../doc/models/tax-statement-list.md).

## Example Usage

```ruby
authorization = 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkZEWCBUYXggVEYgUnVsZXMiLCJpYXQiOjE1MTYyMzkwMjJ9.SZGaxSt9EXqK1GbYTckZbygBDiqS1KaZybzzqf2VxOw'

x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

accept = 'Accept: application/json'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

tax_year = 2023

result_type = ResultType::LIGHTWEIGHT

result = tax_forms_controller.search_for_tax_forms(
  authorization,
  x_fapi_interaction_id,
  accept,
  fdx_api_actor_type: fdx_api_actor_type,
  fdx_api_data_recipient_id: fdx_api_data_recipient_id,
  tax_year: tax_year,
  result_type: result_type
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
  "statements": [
    {
      "taxYear": 2020,
      "taxStatementId": "9876987698769876",
      "attributes": [
        {
          "name": "federalTaxWithheld",
          "value": "4014.00"
        }
      ],
      "taxDataType": "JSON",
      "forms": [
        {
          "tax1099Div": {
            "taxYear": 2020,
            "taxFormId": "9876987698769876",
            "taxFormDate": "2021-03-30",
            "additionalInformation": "FDX v6.0",
            "taxFormType": "Tax1099Div"
          }
        }
      ]
    },
    {
      "taxYear": 2020,
      "taxStatementId": "6543654365436543",
      "attributes": [
        {
          "name": "federalTaxWithheld",
          "value": "4011.00"
        }
      ],
      "taxDataType": "JSON",
      "forms": [
        {
          "tax1099Int": {
            "taxYear": 2020,
            "taxFormId": "6543654365436543",
            "taxFormDate": "2021-03-30",
            "additionalInformation": "FDX v6.0",
            "taxFormType": "Tax1099Int"
          }
        }
      ]
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Request is invalid or parameter values are not supported | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Tax Form not Found | [`ErrorException`](../../doc/models/error-exception.md) |
| 406 | Content Type not Supported | [`ErrorException`](../../doc/models/error-exception.md) |
| 409 | Tax forms are not currently available for this account or this year | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |


# Get Tax Form

Get the form image or TaxStatement as json for a single tax document for the customer. Use [HTTP Accept request-header](https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html) to specify desired content types. See `AcceptHeader` definition for typical values

```ruby
def get_tax_form(tax_form_id,
                 authorization,
                 x_fapi_interaction_id,
                 accept,
                 fdx_api_actor_type: nil,
                 fdx_api_data_provider_id: nil,
                 fdx_api_data_recipient_id: nil,
                 tax_data_type: nil)
```

## Authentication

This endpoint requires [TaxBasicAuth](../../doc/auth/basic-authentication.md) **OR** [OAuthFapi1Advanced](../../doc/auth/oauth-2-authorization-code-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tax_form_id` | `String` | Template, Required | The unique ID for this tax form or tax statement<br><br>**Constraints**: *Maximum Length*: `256` |
| `authorization` | `String` | Header, Required | The [Authorization HTTP request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) provides credentials to allow access to a protected resources |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `accept` | `String` | Header, Required | Use the [Accept HTTP request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept) to indicate one or more content types to request for the search result response. Use `application/json` to request data, `application/pdf`, `application/zip` or `image/*` MIME-types to request images. In comma-separated array format using values typically from './fdxapi.components.yaml#/components/schemas/ContentTypes' enumeration. Use in combination with TaxDataTypeQuery parameter to request `application/json` responses in 'JSON' or 'BASE64_PDF' format for tax form data |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |
| `tax_data_type` | [`TypeDataType`](../../doc/models/type-data-type.md) | Query, Optional | Use taxDataType to request `application/json` tax form data response in 'JSON' or 'BASE64_PDF' format. Omit if either format is acceptable. Used in combination with AcceptHeader requesting `application/json` response |

## Requires scope

### OAuthFapi1Advanced

`fdx:tax:read`

## Response Type

**200**: The document image or TaxStatement as json for a single tax document for the customer. A single document can include multiple IRS tax forms and/or other reporting statements as delivered by providers

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`TaxStatement4`](../../doc/models/tax-statement-4.md).

## Example Usage

```ruby
tax_form_id = 'taxFormId2'

authorization = 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkZEWCBUYXggVEYgUnVsZXMiLCJpYXQiOjE1MTYyMzkwMjJ9.SZGaxSt9EXqK1GbYTckZbygBDiqS1KaZybzzqf2VxOw'

x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

accept = 'Accept: application/json'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = tax_forms_controller.get_tax_form(
  tax_form_id,
  authorization,
  x_fapi_interaction_id,
  accept,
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
  "taxYear": 2020,
  "taxStatementId": "1234123412341234",
  "attributes": [
    {
      "name": "Total tax withheld",
      "value": "8025.00"
    }
  ],
  "issuer": {
    "tin": "12-3456789",
    "partyType": "BUSINESS",
    "businessName": {
      "name1": "Financial Data Exchange"
    },
    "address": {
      "line1": "12020 Sunrise Valley Dr",
      "unitType": "Suite",
      "unitNumber": "230",
      "city": "Reston",
      "region": "VA",
      "postalCode": "20191",
      "country": "US"
    },
    "phone": {
      "number": "8885551212"
    }
  },
  "recipient": {
    "tin": "xxx-xx-1234",
    "partyType": "INDIVIDUAL",
    "individualName": {
      "first": "Kris",
      "middle": "Q",
      "last": "Public"
    },
    "address": {
      "line1": "1 Main St",
      "city": "Melrose",
      "region": "NY",
      "postalCode": "12121",
      "country": "US"
    }
  },
  "taxDataType": "JSON",
  "forms": [
    {
      "tax1099Div": {
        "taxYear": 2020,
        "taxFormId": "9876987698769876",
        "taxFormDate": "2021-03-30",
        "additionalInformation": "FDX v6.0",
        "taxFormType": "Tax1099Div",
        "foreignAccountTaxCompliance": false,
        "accountNumber": "111-5555555",
        "ordinaryDividends": 1107,
        "qualifiedDividends": 1208,
        "totalCapitalGain": 2109,
        "unrecaptured1250Gain": 2210,
        "section1202Gain": 2311,
        "collectiblesGain": 2412,
        "nonTaxableDistribution": 3013,
        "federalTaxWithheld": 4014,
        "section199ADividends": 5015,
        "investmentExpenses": 6016,
        "foreignTaxPaid": 7017,
        "foreignCountry": "Mexico",
        "cashLiquidation": 9019,
        "nonCashLiquidation": 10020,
        "taxExemptInterestDividend": 11021,
        "specifiedPabInterestDividend": 12022,
        "stateAndLocal": [
          {
            "stateCode": "NY",
            "state": {
              "taxWithheld": 15023,
              "taxId": "14-000023"
            }
          }
        ]
      }
    },
    {
      "tax1099Int": {
        "taxYear": 2020,
        "taxFormId": "6543654365436543",
        "taxFormDate": "2021-03-30",
        "additionalInformation": "FDX v6.0",
        "taxFormType": "Tax1099Int",
        "foreignAccountTaxCompliance": false,
        "accountNumber": "111-5555555",
        "payerRtn": "007007007",
        "interestIncome": 1008,
        "earlyWithdrawalPenalty": 2009,
        "usBondInterest": 3010,
        "federalTaxWithheld": 4011,
        "investmentExpenses": 5012,
        "foreignTaxPaid": 6013,
        "foreignCountry": "Canada",
        "taxExemptInterest": 8015,
        "specifiedPabInterest": 9016,
        "marketDiscount": 10017,
        "bondPremium": 11018,
        "usBondPremium": 12019,
        "taxExemptBondPremium": 13020,
        "cusipNumber": "CUSIP",
        "stateAndLocal": [
          {
            "stateCode": "NY",
            "state": {
              "taxWithheld": 17022,
              "taxId": "15-000022"
            }
          }
        ]
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Account ID is required for searching or validating authorization | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Tax Form for provided Tax Form ID was not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 406 | Content Type not Supported | [`ErrorException`](../../doc/models/error-exception.md) |
| 409 | Tax forms are not currently available for this account or this year | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

