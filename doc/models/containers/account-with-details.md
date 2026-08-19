
# Account with Details

An instance of an account with full details

## Data Type

`AnnuityAccountEntity | BuyNowPayLaterAccountEntity | CommercialAccountEntity | DepositAccountEntity | DigitalWalletAccountEntity | InsuranceAccountEntity | InvestmentAccountEntity | LineOfCreditAccountEntity | LoanAccountEntity`

## Cases

| Type |
|  --- |
| [`AnnuityAccountEntity`](../../../doc/models/annuity-account-entity.md) |
| [`BuyNowPayLaterAccountEntity`](../../../doc/models/buy-now-pay-later-account-entity.md) |
| [`CommercialAccountEntity`](../../../doc/models/commercial-account-entity.md) |
| [`DepositAccountEntity`](../../../doc/models/deposit-account-entity.md) |
| [`DigitalWalletAccountEntity`](../../../doc/models/digital-wallet-account-entity.md) |
| [`InsuranceAccountEntity`](../../../doc/models/insurance-account-entity.md) |
| [`InvestmentAccountEntity`](../../../doc/models/investment-account-entity.md) |
| [`LineOfCreditAccountEntity`](../../../doc/models/line-of-credit-account-entity.md) |
| [`LoanAccountEntity`](../../../doc/models/loan-account-entity.md) |

## AnnuityAccountEntity

### Initialization Code

#### Example

```ruby
value = AnnuityAccountEntity.new(
  payout_start_date: Date.iso8601('2021-07-15'),
  payout_end_date: Date.iso8601('2021-07-15'),
  last_activity_date: Date.iso8601('2021-07-15'),
  account_category: 'Annuity Account entity',
  account_open_date: Date.iso8601('2021-07-15'),
  account_close_date: Date.iso8601('2021-07-15')
)
```

## BuyNowPayLaterAccountEntity

### Initialization Code

#### Example

```ruby
value = BuyNowPayLaterAccountEntity.new(
  balance_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  last_activity_date: Date.iso8601('2021-07-15'),
  account_category: 'Buy Now Pay Later Account entity',
  account_open_date: Date.iso8601('2021-07-15'),
  account_close_date: Date.iso8601('2021-07-15')
)
```

## CommercialAccountEntity

### Initialization Code

#### Example

```ruby
value = CommercialAccountEntity.new(
  balance_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  last_activity_date: Date.iso8601('2021-07-15'),
  account_category: 'Commercial Account entity',
  account_open_date: Date.iso8601('2021-07-15'),
  account_close_date: Date.iso8601('2021-07-15')
)
```

## DepositAccountEntity

### Initialization Code

#### Example

```ruby
value = DepositAccountEntity.new(
  balance_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  maturity_date: Date.iso8601('2021-07-15'),
  last_activity_date: Date.iso8601('2021-07-15'),
  account_category: 'Deposit Account entity',
  account_open_date: Date.iso8601('2021-07-15'),
  account_close_date: Date.iso8601('2021-07-15')
)
```

## DigitalWalletAccountEntity

### Initialization Code

#### Example

```ruby
value = DigitalWalletAccountEntity.new(
  balance_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  last_activity_date: Date.iso8601('2021-07-15'),
  account_category: 'Digital Wallet account entity',
  account_open_date: Date.iso8601('2021-07-15'),
  account_close_date: Date.iso8601('2021-07-15')
)
```

## InsuranceAccountEntity

### Initialization Code

#### Example

```ruby
value = InsuranceAccountEntity.new(
  policy_start_date: Date.iso8601('2021-07-15'),
  policy_end_date: Date.iso8601('2021-07-15'),
  last_activity_date: Date.iso8601('2021-07-15'),
  account_category: 'Insurance Account entity',
  account_open_date: Date.iso8601('2021-07-15'),
  account_close_date: Date.iso8601('2021-07-15')
)
```

## InvestmentAccountEntity

### Initialization Code

#### Example

```ruby
value = InvestmentAccountEntity.new(
  balance_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  last_activity_date: Date.iso8601('2021-07-15'),
  account_category: 'Investment Account entity',
  account_open_date: Date.iso8601('2021-07-15'),
  account_close_date: Date.iso8601('2021-07-15')
)
```

## LineOfCreditAccountEntity

### Initialization Code

#### Example

```ruby
value = LineOfCreditAccountEntity.new(
  balance_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  fee_schedule: 'Fees can range from 2.59% to 2.99%, plus 49 cents.',
  last_activity_date: Date.iso8601('2021-07-15'),
  account_category: 'Line of Credit Account entity',
  account_open_date: Date.iso8601('2021-07-15'),
  account_close_date: Date.iso8601('2021-07-15')
)
```

## LoanAccountEntity

### Initialization Code

#### Example

```ruby
value = LoanAccountEntity.new(
  balance_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  originating_date: Date.iso8601('2021-07-15'),
  next_payment_date: Date.iso8601('2021-07-15'),
  last_payment_date: Date.iso8601('2021-07-15'),
  maturity_date: Date.iso8601('2021-07-15'),
  last_activity_date: Date.iso8601('2021-07-15'),
  account_category: 'Loan Account entity',
  account_open_date: Date.iso8601('2021-07-15'),
  account_close_date: Date.iso8601('2021-07-15')
)
```

