
# Insurance Account Entity

An insurance account type and properties such as category, premium, and payment term information

*This model accepts additional fields of type Object.*

## Structure

`InsuranceAccountEntity`

## Inherits From

[`AccountEntity`](../../doc/models/account-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `earned_interest` | [`InterestRateEntity3`](../../doc/models/interest-rate-entity-3.md) | Optional | The periodic (usually monthly) interest rate earned on account cash balances |
| `policy_premium` | `Float` | Optional | The amount of the user's premium |
| `policy_premium_term` | [`PolicyPremiumTermType2`](../../doc/models/policy-premium-term-type-2.md) | Optional | The payment term for the premium |
| `policy_start_date` | `Date` | Optional | The premium start date |
| `policy_status` | [`PolicyStatus2`](../../doc/models/policy-status-2.md) | Optional | The status of an insurance policy account |
| `policy_end_date` | `Date` | Optional | The premium end date |
| `policy_coverage_amount` | `Float` | Optional | Total amount of money the user is insured for |
| `transactions` | [`Array[InsuranceTransactionEntity]`](../../doc/models/insurance-transaction-entity.md) | Optional | Transactions on the insurance account. Deprecated in release V6.3.1 and will be removed in next major release. Transactions are returned in the `searchForAccountTransactions` operation response. |
| `bills` | [`Array[BillEntity]`](../../doc/models/bill-entity.md) | Optional | Payments due on the insurance account |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
insurance_account_entity = InsuranceAccountEntity.new(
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
  policy_premium: 191.26,
  policy_premium_term: PolicyPremiumTermType2::ANNUAL,
  policy_start_date: Date.iso8601('2021-07-15'),
  policy_status: PolicyStatus2::ACTIVE,
  policy_end_date: Date.iso8601('2021-07-15'),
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
  account_category: 'Insurance Account entity',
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

