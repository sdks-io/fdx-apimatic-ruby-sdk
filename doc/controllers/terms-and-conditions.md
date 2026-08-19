# Terms and Conditions

```ruby
terms_and_conditions_controller = client.terms_and_conditions
```

## Class Name

`TermsAndConditionsController`


# Get Terms and Conditions

Retrieve the full static terms and conditions for the account identified by `{accountId}`. Use the [Accept HTTP request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept) to indicate one or more content types to request for the response in comma-separated string array format. Use `application/json` to request data (and embedded URI links to documents or HTML pages), or `application/pdf` or `application/zip` to request documents

:information_source: **Note** This endpoint does not require authentication.

```ruby
def get_terms_and_conditions(x_fapi_interaction_id,
                             account_id,
                             accept_language: nil,
                             fdx_api_actor_type: nil,
                             fdx_api_data_provider_id: nil,
                             fdx_api_data_recipient_id: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_fapi_interaction_id` | `UUID \| String` | Header, Required | Unique identifier for this interaction, as defined by [FAPI 2.0 Implementation Advice, 2.2.1 x-fapi-interaction-id](https://openid.bitbucket.io/fapi/fapi-2_0-implementation_advice.html#name-x-fapi-interaction-id) |
| `account_id` | `String` | Template, Required | Account Identifier |
| `accept_language` | `String` | Header, Optional | Use the [Accept-Language HTTP request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Accept-Language) to indicate one or more languages to request for the response content in comma-separated string array format. English (code `en`) is the default if header is not sent. Spanish is `es` and French is `fr`. Provider may support any languages they choose |
| `fdx_api_actor_type` | [`FdxApiActorType`](../../doc/models/fdx-api-actor-type.md) | Header, Optional | Identifies whether the customer is present (USER) or it is a BATCH operation |
| `fdx_api_data_provider_id` | `String` | Header, Optional | ID for the financial institution responding to the request<br><br>**Constraints**: *Maximum Length*: `256` |
| `fdx_api_data_recipient_id` | `Array[String]` | Header, Optional | ID(s) for the data recipient(s) on whose behalf the request is being made<br><br>**Constraints**: *Maximum Length*: `256` |

## Response Type

**200**: Terms and Conditions data elements

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type `BaseDepositAccountTermsAndConditions | BaseLineOfCreditAccountTermsAndConditions`.

## Example Usage

```ruby
x_fapi_interaction_id = 'c770aef3-6784-41f7-8e0e-ff5f97bddb3a'

account_id = 'accountId0'

accept_language = 'Accept-Language: es'

fdx_api_actor_type = FdxApiActorType::BATCH

fdx_api_data_recipient_id = [
  'FDX-API-Data-Recipient-Id: c770aef3-6784-41f7'
]

result = terms_and_conditions_controller.get_terms_and_conditions(
  x_fapi_interaction_id,
  account_id,
  accept_language: accept_language,
  fdx_api_actor_type: fdx_api_actor_type,
  fdx_api_data_recipient_id: fdx_api_data_recipient_id
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response

```
{
  "productId": "MyBank_PremiumSavings_001",
  "uris": [
    {
      "uri": "http://www.fdx.org/products/depositsTerms.pdf",
      "title": "Deposit Account Terms and Conditions",
      "type": "PDF",
      "lang": "en",
      "effectiveDate": "2021-07-15",
      "expireDate": "2099-12-31"
    }
  ],
  "rewardsTermsAndConditions": {
    "rewardProgramId": "DebitCardRewards_001",
    "uris": [
      {
        "uri": "http://www.fdx.org/products/DebitRewardsTerms.pdf",
        "title": "Debit Card Rewards Terms and Conditions",
        "type": "PDF",
        "lang": "en",
        "effectiveDate": "2021-07-15",
        "expireDate": "2099-12-31"
      }
    ]
  },
  "accountCategory": "DEPOSIT_ACCOUNT",
  "initial": {
    "effectiveDate": "2025-01-02",
    "arbitrationProvision": true,
    "cardReplacementFee": 0,
    "paperStatementsFee": 0,
    "domesticAtmFee": 0,
    "foreignAtmForeignCurrencyAdvanceFee": 25,
    "foreignAtmUsDollarAdvanceFee": 4,
    "foreignPurchaseForeignCurrencyFee": 10,
    "transactionLimits": [
      {
        "limit": 300,
        "type": "ATMWITHDRAWAL"
      }
    ],
    "promotions": [
      {
        "type": "New account opening 6 months zero interest rate",
        "balance": 0,
        "promotionApr": 0,
        "balanceSubjectToInterestRate": 5000,
        "daysInBillingCycle": 30,
        "interestCharge": 8,
        "startDate": "2025-01-02",
        "endDate": "2025-07-02",
        "transactionDate": "2025-04-02",
        "specialTermsEndDate": "2025-07-02",
        "balanceSubjectToDeferredInterest": 10000,
        "deferredInterestCharge": 18,
        "specialTermsBalance": 0
      }
    ],
    "monthlyAccountFee": 5,
    "accountClosureFee": 0,
    "accountInactivityFee": 5,
    "incomingTransferFee": 0,
    "incomingWireFee": 0,
    "nonsufficientFundsFee": 30,
    "maximumMonthlyWithdrawals": 0,
    "excessWithdrawalsFee": 0,
    "overdraftFee": 30,
    "overdraftFeeWaiverBalance": 0,
    "overdraftFeeWaiverDebit": 0,
    "dailyOverdraftFeesCap": 0,
    "overdraftProtectionFee": 0,
    "overdraftOptInProvision": true,
    "overdraftAllowed": true,
    "moneyOrderFee": 5,
    "cashiersCheckFee": 0,
    "domesticOutgoingWireFee": 30,
    "internationalOutgoingWireFee": 45,
    "returnedPaymentFee": 30,
    "fixedFinanceChargeFee": 5,
    "checkRedepositFee": 15,
    "stopPaymentFee": 5,
    "monthlyFeeWaiverDirectDeposit": 0,
    "monthlyFeeWaiverBalance": 0,
    "monthlyFeeWaiverBalanceType": "string",
    "interestRateTiers": [
      {
        "apy": 1,
        "minimumBalance": 0
      },
      {
        "apy": 3,
        "minimumBalance": 1000
      }
    ]
  },
  "current": {
    "effectiveDate": "2021-07-15",
    "transactionLimits": [
      {
        "limit": 200,
        "type": "ATMWITHDRAWAL"
      }
    ],
    "monthlyAccountFee": 15
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Accept header media type(s) sent by client are not supported | [`ErrorException`](../../doc/models/error-exception.md) |
| 404 | Account with id not found | [`ErrorException`](../../doc/models/error-exception.md) |
| 500 | Catch-all exception where request was not processed due to an internal outage/issue. Consider other more specific errors before using this error | [`ErrorException`](../../doc/models/error-exception.md) |
| 501 | Error when FdxVersion in Header is not one of those implemented at backend | [`ErrorException`](../../doc/models/error-exception.md) |
| 503 | System is down for maintenance | [`ErrorException`](../../doc/models/error-exception.md) |

