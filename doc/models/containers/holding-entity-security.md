
# Holding Entity Security

## Data Type

`AnnuitySecurityEntity | BondSecurityEntity | CertificateOfDepositSecurityEntity | DebtSecurityEntity | DigitalAssetSecurityEntity | MutualFundSecurityEntity | OptionSecurityEntity | OtherSecurityEntity | StockSecurityEntity | SweepSecurityEntity`

## Cases

| Type |
|  --- |
| [`AnnuitySecurityEntity`](../../../doc/models/annuity-security-entity.md) |
| [`BondSecurityEntity`](../../../doc/models/bond-security-entity.md) |
| [`CertificateOfDepositSecurityEntity`](../../../doc/models/certificate-of-deposit-security-entity.md) |
| [`DebtSecurityEntity`](../../../doc/models/debt-security-entity.md) |
| [`DigitalAssetSecurityEntity`](../../../doc/models/digital-asset-security-entity.md) |
| [`MutualFundSecurityEntity`](../../../doc/models/mutual-fund-security-entity.md) |
| [`OptionSecurityEntity`](../../../doc/models/option-security-entity.md) |
| [`OtherSecurityEntity`](../../../doc/models/other-security-entity.md) |
| [`StockSecurityEntity`](../../../doc/models/stock-security-entity.md) |
| [`SweepSecurityEntity`](../../../doc/models/sweep-security-entity.md) |

## AnnuitySecurityEntity

### Initialization Code

#### Example

```ruby
value = AnnuitySecurityEntity.new(
  payout_start_date: Date.iso8601('2021-07-15'),
  payout_end_date: Date.iso8601('2021-07-15'),
  security_category: 'Annuity Security entity'
)
```

## BondSecurityEntity

### Initialization Code

#### Example

```ruby
value = BondSecurityEntity.new(
  security_category: 'Bond Security entity'
)
```

## CertificateOfDepositSecurityEntity

### Initialization Code

#### Example

```ruby
value = CertificateOfDepositSecurityEntity.new(
  maturity_date: Date.iso8601('2021-07-15'),
  security_category: 'Certificate Of Deposit Security entity'
)
```

## DebtSecurityEntity

### Initialization Code

#### Example

```ruby
value = BondSecurityEntity.new(
  coupon_date: Date.iso8601('2021-07-15'),
  call_date: Date.iso8601('2021-07-15'),
  bond_maturity_date: Date.iso8601('2021-07-15'),
  security_category: 'Bond Security entity'
)
```

## DigitalAssetSecurityEntity

### Initialization Code

#### Example

```ruby
value = DigitalAssetSecurityEntity.new(
  security_category: 'Digital Asset Security entity'
)
```

## MutualFundSecurityEntity

### Initialization Code

#### Example

```ruby
value = MutualFundSecurityEntity.new(
  yield_as_of_date: Date.iso8601('2021-07-15'),
  security_category: 'Mutual Fund Security entity'
)
```

## OptionSecurityEntity

### Initialization Code

#### Example

```ruby
value = OptionSecurityEntity.new(
  expire_date: Date.iso8601('2021-07-15'),
  security_category: 'Option Security entity'
)
```

## OtherSecurityEntity

### Initialization Code

#### Example

```ruby
value = OtherSecurityEntity.new(
  security_category: 'Other Security entity'
)
```

## StockSecurityEntity

### Initialization Code

#### Example

```ruby
value = StockSecurityEntity.new(
  yield_as_of_date: Date.iso8601('2021-07-15'),
  security_category: 'Stock Security entity'
)
```

## SweepSecurityEntity

### Initialization Code

#### Example

```ruby
value = SweepSecurityEntity.new(
  balance_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  security_category: 'Sweep Security entity'
)
```

