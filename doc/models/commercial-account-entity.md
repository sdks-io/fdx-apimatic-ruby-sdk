
# Commercial Account Entity

Information for a commercial account type

*This model accepts additional fields of type Object.*

## Structure

`CommercialAccountEntity`

## Inherits From

[`AccountEntity`](../../doc/models/account-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `earned_interest` | [`InterestRateEntity1`](../../doc/models/interest-rate-entity-1.md) | Optional | The periodic (usually monthly) interest rate earned on account balances |
| `balance_as_of` | `DateTime` | Optional | As-of date of balances |
| `opening_ledger_balance` | `Float` | Optional | Opening ledger balance |
| `closing_ledger_balance` | `Float` | Optional | Closing ledger balance |
| `current_ledger_balance` | `Float` | Optional | Current ledger balance |
| `opening_available_balance` | `Float` | Optional | Opening available balance |
| `current_available_balance` | `Float` | Optional | Current available balance |
| `closing_available_balance` | `Float` | Optional | Closing available balance |
| `next_day_available_balance` | `Float` | Optional | Next day's available balance |
| `two_days_plus_available_balance` | `Float` | Optional | Two days out's available balance |
| `number_of_outstanding_credits` | `Integer` | Optional | Number of outstanding credit transactions |
| `outstanding_credits_amount` | `Float` | Optional | Total amount of outstanding credits |
| `number_of_outstanding_debits` | `Integer` | Optional | Number of outstanding debit transactions |
| `outstanding_debits_amount` | `Float` | Optional | Total amount of outstanding debits |
| `transactions` | [`Array[CommercialTransactionEntity]`](../../doc/models/commercial-transaction-entity.md) | Optional | Transactions on the commercial account. Deprecated in release V6.3.1 and will be removed in next major release. Transactions are returned in the `searchForAccountTransactions` operation response |
| `commercial_balances` | [`Array[CommercialBalanceEntity]`](../../doc/models/commercial-balance-entity.md) | Optional | A list of specific treasury management defined balances |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
commercial_account_entity = CommercialAccountEntity.new(
  earned_interest: InterestRateEntity1.new(
    rate: 186.4,
    rate_as_of: Date.iso8601('2016-03-13'),
    compounding_period: CompoundingPeriod3::ANNUALLY,
    prior_rate: 234.7,
    type: InterestRateType1::VARIABLE,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  balance_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  opening_ledger_balance: 84.44,
  closing_ledger_balance: 93.94,
  current_ledger_balance: 240.82,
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
  account_category: 'Commercial Account entity',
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

