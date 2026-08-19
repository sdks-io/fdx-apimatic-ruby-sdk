
# Account Entity

An abstract account entity that concrete account entities extend

*This model accepts additional fields of type Object.*

## Structure

`AccountEntity`

## Inherits From

[`AccountDescriptorEntity`](../../doc/models/account-descriptor-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `line_of_business` | `String` | Optional | The name of the line of business of this account, when type is OTHER |
| `line_of_business_type` | [`LineOfBusinessType2`](../../doc/models/line-of-business-type-2.md) | Optional | The enumerated line of business of this account, one of COMMERCIAL, CONSUMER, SMALL_BUSINESS, OTHER. For type OTHER, add your other line of business name in property `lineOfBusiness` |
| `routing_transit_number` | `String` | Optional | The routing transit number (RTN) associated with the account number at the owning institution. FDX v6.3 adds separate bankInstitutionId and bankTransitId properties and deprecates the prior approach to use this field for concatenated Canadian institution IDs. Deprecated with FDX v6.4, instead return through the `getAccountPaymentNetworks` operation as `bankId` for U.S. institutions or `bankInstitutionId` and `bankTransitId` for Canadian institutions |
| `balance_type` | [`BalanceType2`](../../doc/models/balance-type-2.md) | Optional | ASSET (positive transaction amount increases balance), LIABILITY (positive transaction amount decreases balance) |
| `contact` | [`AccountContactEntity`](../../doc/models/account-contact-entity.md) | Optional | Contact information associated with this account. Deprecated in release V6.3.1 and will be removed in next major release. Provider should return contact in the getAccountContact operation |
| `interest_rate` | `Float` | Optional | Interest Rate of Account Deprecated with v6.4 in favor of specific named rates on Account subtypes |
| `interest_rate_type` | [`InterestRateType`](../../doc/models/interest-rate-type.md) | Optional | FIXED or VARIABLE Deprecated with v6.4 in favor of specific named rates on Account subtypes |
| `interest_rate_as_of` | `DateTime` | Optional | Date of account's interest rate Deprecated with v6.4 in favor of specific named rates on Account subtypes |
| `prior_interest_rate` | `Float` | Optional | Previous Interest Rate of Account Deprecated with v6.4 in favor of specific named rates on Account subtypes |
| `interest_rate_index` | `String` | Optional | Variable rate index name such as EONIA, EURIBOR, EURREPO, FEFUND, LIBOR, PRIME, SOFR, SONIA, etc. Deprecated with v6.4 in favor of specific named rates on Account subtypes |
| `early_penalty_flag` | `TrueClass \| FalseClass` | Optional | Flag that indicates if there is an early penalty for withdrawal/payoff |
| `transfer_in` | `TrueClass \| FalseClass` | Optional | Account is eligible for incoming transfers from accounts at the same institution |
| `transfer_out` | `TrueClass \| FalseClass` | Optional | Account is eligible for outgoing transfers to accounts at the same institution |
| `bill_pay_status` | [`AccountBillPayStatus2`](../../doc/models/account-bill-pay-status-2.md) | Optional | Defines account's ability to participate in bill payments |
| `micr_number` | `String` | Optional | Magnetic Ink Character Recognition (MICR) number for this account at the owning institution. Typically printed on the bottom of checks in two of three parts as<br><br>* Routing number: First on the left, the nine-character number identifies the financial institution;<br>* Account number: In the middle, an account number linked to the specific customer account;<br>* Check number: The four-character check number on the right (omitted here at the account level).<br>  This is sensitive data which should only be exchanged if encrypted<br><br>**Constraints**: *Maximum Length*: `64` |
| `last_activity_date` | `Date` | Optional | Date that last transaction occurred on account |
| `reward_program_id` | `String` | Optional | Long-term persistent identity of rewards program associated with this account<br><br>**Constraints**: *Maximum Length*: `256` |
| `reward_balances` | [`Array[RewardBalanceEntity]`](../../doc/models/reward-balance-entity.md) | Optional | Array of reward balances on the account |
| `transactions_included` | `TrueClass \| FalseClass` | Optional | Default is false. The transactions field on each Account type was deprecated in release V6.3.1 and will be removed in next major release. Transactions are returned in the `searchForAccountTransactions` operation response |
| `bank_institution_id` | `String` | Optional | The Canadian 3-digit Institution (FID) associated with the account number, including leading zeros<br><br>**Constraints**: *Pattern*: `^[0-9]{3}$` |
| `bank_transit_id` | `String` | Optional | The Canadian 5-digit Transit number associated with the account number, including leading zeros<br><br>**Constraints**: *Pattern*: `^[0-9]{5}$` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account_entity = LoanAccountEntity.new(
  charged_interest: InterestRateEntity7.new(
    rate: 186.14,
    rate_as_of: Date.iso8601('2016-03-13'),
    compounding_period: CompoundingPeriod3::SEMIMONTHLY,
    prior_rate: 234.96,
    type: InterestRateType1::FIXED,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  annual_percentage_rate: 224.42,
  balance_as_of: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  principal_balance: 32.64,
  escrow_balance: 61.1,
  line_of_business: 'lineOfBusiness8',
  line_of_business_type: LineOfBusinessType2::OTHER,
  routing_transit_number: 'routingTransitNumber0',
  balance_type: BalanceType2::ASSET,
  contact: AccountContactEntity.new(
    emails: [
      'emails1',
      'emails2',
      'emails3'
    ],
    addresses: [
      DeliveryAddress.new(
        line1: 'line16',
        line2: 'line28',
        line3: 'line36',
        city: 'city4',
        region: 'region0',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      DeliveryAddress.new(
        line1: 'line16',
        line2: 'line28',
        line3: 'line36',
        city: 'city4',
        region: 'region0',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      DeliveryAddress.new(
        line1: 'line16',
        line2: 'line28',
        line3: 'line36',
        city: 'city4',
        region: 'region0',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    telephones: [
      TelephoneNumberPlusExtension.new(
        type: TelephoneNumberPurpose2::HOME,
        country: 'country0',
        number: 'number4',
        network: TelephoneNetwork::PAGER,
        primary: false,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      TelephoneNumberPlusExtension.new(
        type: TelephoneNumberPurpose2::HOME,
        country: 'country0',
        number: 'number4',
        network: TelephoneNetwork::PAGER,
        primary: false,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    holders: [
      AccountHolderEntity.new(
        emails: [
          'emails5',
          'emails6'
        ],
        addresses: [
          DeliveryAddress.new(
            line1: 'line16',
            line2: 'line28',
            line3: 'line36',
            city: 'city4',
            region: 'region0',
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          DeliveryAddress.new(
            line1: 'line16',
            line2: 'line28',
            line3: 'line36',
            city: 'city4',
            region: 'region0',
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        telephones: [
          TelephoneNumberPlusExtension.new(
            type: TelephoneNumberPurpose2::HOME,
            country: 'country0',
            number: 'number4',
            network: TelephoneNetwork::PAGER,
            primary: false,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        date_of_birth: Date.iso8601('2016-03-13'),
        tax_id: 'taxId2',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      AccountHolderEntity.new(
        emails: [
          'emails5',
          'emails6'
        ],
        addresses: [
          DeliveryAddress.new(
            line1: 'line16',
            line2: 'line28',
            line3: 'line36',
            city: 'city4',
            region: 'region0',
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          DeliveryAddress.new(
            line1: 'line16',
            line2: 'line28',
            line3: 'line36',
            city: 'city4',
            region: 'region0',
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        telephones: [
          TelephoneNumberPlusExtension.new(
            type: TelephoneNumberPurpose2::HOME,
            country: 'country0',
            number: 'number4',
            network: TelephoneNetwork::PAGER,
            primary: false,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        date_of_birth: Date.iso8601('2016-03-13'),
        tax_id: 'taxId2',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  last_activity_date: Date.iso8601('2021-07-15'),
  account_category: 'Loan Account entity',
  account_id: 'accountId6',
  parent_account_id: 'parentAccountId4',
  error: Error3.new(
    code: 'code2',
    message: 'message4',
    debug_message: 'debugMessage4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  account_type: AccountType3::CHECKING,
  account_open_date: Date.iso8601('2021-07-15'),
  account_close_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

