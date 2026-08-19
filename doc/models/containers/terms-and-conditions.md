
# Terms and Conditions

Response entity for terms and conditions data elements

## Data Type

`BaseDepositAccountTermsAndConditions | BaseLineOfCreditAccountTermsAndConditions`

## Cases

| Type |
|  --- |
| [`BaseDepositAccountTermsAndConditions`](../../../doc/models/base-deposit-account-terms-and-conditions.md) |
| [`BaseLineOfCreditAccountTermsAndConditions`](../../../doc/models/base-line-of-credit-account-terms-and-conditions.md) |

## BaseDepositAccountTermsAndConditions

### Initialization Code

#### Example

```ruby
value = BaseDepositAccountTermsAndConditions.new(
  account_category: AccountCategoryDepositType2::ANNUITY_ACCOUNT
)
```

## BaseLineOfCreditAccountTermsAndConditions

### Initialization Code

#### Example

```ruby
value = BaseLineOfCreditAccountTermsAndConditions.new(
  account_category: AccountCategoryLineOfCreditType2::BNPL_ACCOUNT
)
```

