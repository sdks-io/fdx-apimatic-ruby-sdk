
# Oauth Scope Oauth Fapi 1 Advanced

OAuth 2 scopes supported by the API

## Enumeration

`OauthScopeOauthFapi1Advanced`

## Fields

| Name | Description |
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

## Example

```ruby
oauth_scope_oauth_fapi1_advanced = OauthScopeOauthFapi1Advanced::FDXINVESTMENTSREAD
```

