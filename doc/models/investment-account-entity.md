
# Investment Account Entity

An investment account type and information such as balances, transactions, holdings and privileges

*This model accepts additional fields of type Object.*

## Structure

`InvestmentAccountEntity`

## Inherits From

[`AccountEntity`](../../doc/models/account-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `earned_interest` | [`InterestRateEntity3`](../../doc/models/interest-rate-entity-3.md) | Optional | The periodic (usually monthly) interest rate earned on account cash balances |
| `balance_as_of` | `DateTime` | Optional | As-of date for balances |
| `allowed_check_writing` | `TrueClass \| FalseClass` | Optional | Check writing privileges |
| `allowed_option_trade` | `TrueClass \| FalseClass` | Optional | Allowed to trade options |
| `current_value` | `Float` | Optional | Total current value of all investments |
| `holdings` | [`Array[HoldingEntity]`](../../doc/models/holding-entity.md) | Optional | Holdings in the investment account |
| `open_orders` | [`Array[OpenOrderEntity]`](../../doc/models/open-order-entity.md) | Optional | Open orders in the investment account |
| `contribution` | [`Array[ContributionEntity]`](../../doc/models/contribution-entity.md) | Optional | Describes how new contributions are distributed among the available securities |
| `vesting` | [`Array[VestingEntity]`](../../doc/models/vesting-entity.md) | Optional | Provides the past, present, and future vesting schedule and percentages |
| `investment_loans` | [`Array[InvestmentLoanEntity]`](../../doc/models/investment-loan-entity.md) | Optional | Investment loans in the account |
| `available_cash_balance` | `Float` | Optional | Cash balance across all sub-accounts. Should include sweep funds |
| `margin` | `TrueClass \| FalseClass` | Optional | Margin trading is allowed |
| `margin_balance` | `Float` | Optional | Margin balance |
| `short_balance` | `Float` | Optional | Short balance |
| `rollover_amount` | `Float` | Optional | Rollover amount |
| `employer_name` | `String` | Optional | Name of the employer in investment 401k Plan |
| `broker_id` | `String` | Optional | Unique identifier FI |
| `plan_id` | `String` | Optional | Plan number for Investment 401k plan |
| `calendar_year_for_401_k` | `Integer` | Optional | The calendar year for this 401k account |
| `balance_list` | [`Array[InvestmentBalanceEntity]`](../../doc/models/investment-balance-entity.md) | Optional | List of balances. Aggregate of name value pairs |
| `daily_change` | `Float` | Optional | Daily change |
| `percentage_change` | `Float` | Optional | Percentage change |
| `transactions` | [`Array[InvestmentTransactionEntity]`](../../doc/models/investment-transaction-entity.md) | Optional | Transactions on the investment account. Deprecated in release V6.3.1 and will be removed in next major release. Transactions are returned in the `searchForAccountTransactions` operation response. |
| `pension_source` | [`Array[PensionSourceEntity]`](../../doc/models/pension-source-entity.md) | Optional | Pension sources in the investment account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
investment_account_entity = InvestmentAccountEntity.new(
  earned_interest: InterestRateEntity3.new(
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
  allowed_check_writing: false,
  allowed_option_trade: false,
  current_value: 167.58,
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
  account_category: 'Investment Account entity',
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

