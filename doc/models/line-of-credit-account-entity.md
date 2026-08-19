
# Line of Credit Account Entity

A line of credit account

*This model accepts additional fields of type Object.*

## Structure

`LineOfCreditAccountEntity`

## Inherits From

[`AccountEntity`](../../doc/models/account-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bills` | [`Array[BillEntity]`](../../doc/models/bill-entity.md) | Optional | Payments due on the line of credit account |
| `scheduled_payments` | [`Array[ScheduledPaymentEntity]`](../../doc/models/scheduled-payment-entity.md) | Optional | Array of payments scheduled |
| `charged_interest` | [`InterestRateEntity6`](../../doc/models/interest-rate-entity-6.md) | Optional | The periodic interest rate on the line of credit |
| `balance_as_of` | `DateTime` | Optional | As-of date for balances |
| `credit_line` | `Float` | Optional | Credit limit |
| `available_credit` | `Float` | Optional | Available credit |
| `next_payment_amount` | `Float` | Optional | The amount of the next payment. This may differ from `minimumPaymentAmount` if the customer pays more than their minimum or pays out of cycle. This property is deprecated in favor of `amount` in `ScheduledPayments` and will be removed with a future major release |
| `next_payment_date` | `Date` | Optional | Due date of next payment. May differ from statementAmountDueDate if the customer pays out of cycle. Deprecated in favor of `date` in `ScheduledPayments`, will be removed with a future major release |
| `principal_balance` | `Float` | Optional | Principal balance |
| `current_balance` | `Float` | Optional | Current balance of the line of credit |
| `minimum_payment_amount` | `Float` | Optional | Minimum payment amount from last statement balance, which is due at `statementAmountDueDate`. Deprecated in favor of `minimumPaymentDue` in `Bills`, will be removed with a future major release |
| `last_payment_amount` | `Float` | Optional | Last payment amount. Deprecated in favor of `lastPaymentAmount` in `Bills`, will be removed with a future major release |
| `last_payment_date` | `Date` | Optional | Last payment date. Deprecated in favor of `lastPaymentDate` in `Bills`, will be removed with a future major release |
| `past_due_amount` | `Float` | Optional | Past Due Amount as it appears on the account. The statement past due amount should be populated in the `Bills` object |
| `last_stmt_balance` | `Float` | Optional | Final balance amount at end of last statement. Deprecated in favor of `statementBalance` in `Bills`, will be removed with a future major release |
| `last_stmt_date` | `Date` | Optional | Last Statement Date. Deprecated in favor of `statementDate` in `Bills`, will be removed with a future major release |
| `statement_amount_due_date` | `Date` | Optional | The payment due date listed for the statement balance. Deprecated in favor of `dueDate` in `Bills`, will be removed with a future major release |
| `purchases_apr` | `Float` | Optional | Annual Percentage Rate for purchases |
| `advances_apr` | `Float` | Optional | Annual Percentage Rate for cash advances |
| `transfers_apr` | `Float` | Optional | Annual Percentage Rate for balance transfers. Deprecated. Instead use `balanceTransfersApr` also added in V6.4 and V5.4, will be removed in next major release |
| `cash_advance_limit` | `Float` | Optional | Cash advance limit |
| `available_cash` | `Float` | Optional | Available cash |
| `finance_charges` | `Float` | Optional | Finance charges |
| `card_network` | `String` | Optional | Card network, e.g. `VISA`, `MASTERCARD`, `AMERICAN_EXPRESS`, `DISCOVER`, `INTERLINK`, `STAR` etc. |
| `card_art` | [`CardArtEntity2`](../../doc/models/card-art-entity-2.md) | Optional | Any art associated to the card related to the account |
| `cash_advance_balance` | `Float` | Optional | Total balance of cash advances |
| `transfer_balance` | `Float` | Optional | Total of all balance transfer amounts |
| `ppil_balance` | `Float` | Optional | Total balance of Post Purchase Installment Loans (PPIL) |
| `under_arbitration` | `TrueClass \| FalseClass` | Optional | If `true`, the account is currently under arbitration |
| `fee_schedule` | `String` | Optional | Describes the current fee schedule for the account |
| `ppil_apr` | `Float` | Optional | Current annual percentage rate (APR) for Post Purchase Installment Loans (PPIL) |
| `balance_transfers_apr` | `Float` | Optional | Current annual percentage rate (APR) for Balance Transfers. Replaces duplicate `transfersApr` also added in V6.4 and V5.4 |
| `target_rate_sale_apr` | `Float` | Optional | Current annual percentage rate (APR) for Target Rate Sales |
| `transactions` | [`Array[LineOfCreditTransactionEntity]`](../../doc/models/line-of-credit-transaction-entity.md) | Optional | Transactions on the line-of-credit account. Deprecated in release V6.3.1 and will be removed in next major release. Transactions are returned in the `searchForAccountTransactions` operation response |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
line_of_credit_account_entity = LineOfCreditAccountEntity.new(
  bills: [
    BillEntity.new(
      total_payment_due: 56.72,
      minimum_payment_due: 81.16,
      due_date: Date.iso8601('2016-03-13'),
      auto_pay_enabled: false,
      auto_pay_amount: 91.2,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    BillEntity.new(
      total_payment_due: 56.72,
      minimum_payment_due: 81.16,
      due_date: Date.iso8601('2016-03-13'),
      auto_pay_enabled: false,
      auto_pay_amount: 91.2,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    BillEntity.new(
      total_payment_due: 56.72,
      minimum_payment_due: 81.16,
      due_date: Date.iso8601('2016-03-13'),
      auto_pay_enabled: false,
      auto_pay_amount: 91.2,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  scheduled_payments: [
    ScheduledPaymentEntity.new(
      amount: 63.44,
      date: Date.iso8601('2016-03-13'),
      type: ScheduledPaymentType2::AUTOPAY,
      pay_to_principal: false,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    ScheduledPaymentEntity.new(
      amount: 63.44,
      date: Date.iso8601('2016-03-13'),
      type: ScheduledPaymentType2::AUTOPAY,
      pay_to_principal: false,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  charged_interest: InterestRateEntity6.new(
    rate: 186.14,
    rate_as_of: Date.iso8601('2016-03-13'),
    compounding_period: CompoundingPeriod3::SEMIMONTHLY,
    prior_rate: 234.96,
    type: InterestRateType1::FIXED,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  balance_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  credit_line: 53.08,
  fee_schedule: 'Fees can range from 2.59% to 2.99%, plus 49 cents.',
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
  account_category: 'Line of Credit Account entity',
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

