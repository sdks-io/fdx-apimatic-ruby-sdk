
# Transactions Entity Transactions

## Data Type

`BuyNowPayLaterTransactionEntity | CommercialTransactionEntity | DepositTransactionEntity | DigitalWalletTransactionEntity | InsuranceTransactionEntity | InvestmentTransactionEntity | LineOfCreditTransactionEntity | LoanTransactionEntity`

## Cases

| Type |
|  --- |
| [`BuyNowPayLaterTransactionEntity`](../../../doc/models/buy-now-pay-later-transaction-entity.md) |
| [`CommercialTransactionEntity`](../../../doc/models/commercial-transaction-entity.md) |
| [`DepositTransactionEntity`](../../../doc/models/deposit-transaction-entity.md) |
| [`DigitalWalletTransactionEntity`](../../../doc/models/digital-wallet-transaction-entity.md) |
| [`InsuranceTransactionEntity`](../../../doc/models/insurance-transaction-entity.md) |
| [`InvestmentTransactionEntity`](../../../doc/models/investment-transaction-entity.md) |
| [`LineOfCreditTransactionEntity`](../../../doc/models/line-of-credit-transaction-entity.md) |
| [`LoanTransactionEntity`](../../../doc/models/loan-transaction-entity.md) |

## BuyNowPayLaterTransactionEntity

### Initialization Code

#### Example

```ruby
value = BuyNowPayLaterTransactionEntity.new(
  next_payment_date: Date.iso8601('2021-07-15'),
  posted_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  transaction_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  account_category: 'Buy Now Pay Later Transaction entity'
)
```

## CommercialTransactionEntity

### Initialization Code

#### Example

```ruby
value = CommercialTransactionEntity.new(
  account_category: 'Commercial Transaction entity'
)
```

## DepositTransactionEntity

### Initialization Code

#### Example

```ruby
value = DepositTransactionEntity.new(
  account_category: 'Deposit Transaction entity'
)
```

## DigitalWalletTransactionEntity

### Initialization Code

#### Example

```ruby
value = DigitalWalletTransactionEntity.new(
  account_category: 'Digital Wallet Transaction entity'
)
```

## InsuranceTransactionEntity

### Initialization Code

#### Example

```ruby
value = InsuranceTransactionEntity.new(
  account_category: 'Insurance Transaction entity'
)
```

## InvestmentTransactionEntity

### Initialization Code

#### Example

```ruby
value = InvestmentTransactionEntity.new(
  payroll_date: Date.iso8601('2021-07-15'),
  settlement_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  posted_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  transaction_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  account_category: 'Investment Transaction entity'
)
```

## LineOfCreditTransactionEntity

### Initialization Code

#### Example

```ruby
value = LineOfCreditTransactionEntity.new(
  account_category: 'Line of Credit Transaction entity'
)
```

## LoanTransactionEntity

### Initialization Code

#### Example

```ruby
value = LoanTransactionEntity.new(
  account_category: 'Loan Transaction entity'
)
```

