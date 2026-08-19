
# Base Deposit Account Terms and Conditions

Base type for initial and current terms and conditions for deposit accounts

*This model accepts additional fields of type Object.*

## Structure

`BaseDepositAccountTermsAndConditions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `product_id` | `String` | Optional | Unique ID of the marketed product for which these are the Terms and Conditions<br><br>**Constraints**: *Maximum Length*: `256` |
| `uris` | [`Array[TermsAndConditionsUriEntity]`](../../doc/models/terms-and-conditions-uri-entity.md) | Optional | Static public-facing URIs which return initial or latest account terms and conditions as PDF files or web content |
| `rewards_terms_and_conditions` | [`RewardsTermsAndConditionsEntity2`](../../doc/models/rewards-terms-and-conditions-entity-2.md) | Optional | The PDFs or JSON data elements for the terms and conditions for the account's reward program (and reward categories, if any) |
| `account_category` | [`AccountCategoryDepositType2`](../../doc/models/account-category-deposit-type-2.md) | Required | The specific Account types which have Deposit Terms and Conditions |
| `initial` | [`DepositAccountTermsAndConditionsEntity3`](../../doc/models/deposit-account-terms-and-conditions-entity-3.md) | Optional | The initial Terms and Conditions for this deposit account |
| `current` | [`DepositAccountTermsAndConditionsEntity1`](../../doc/models/deposit-account-terms-and-conditions-entity-1.md) | Optional | Any data elements which have been updated since original Terms and Conditions |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
base_deposit_account_terms_and_conditions = BaseDepositAccountTermsAndConditions.new(
  account_category: AccountCategoryDepositType2::INSURANCE_ACCOUNT,
  product_id: 'productId0',
  uris: [
    TermsAndConditionsUriEntity.new(
      uri: 'uri8',
      title: 'title0',
      type: UriContentType2::HTML,
      lang: 'lang6',
      effective_date: Date.iso8601('2016-03-13'),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    TermsAndConditionsUriEntity.new(
      uri: 'uri8',
      title: 'title0',
      type: UriContentType2::HTML,
      lang: 'lang6',
      effective_date: Date.iso8601('2016-03-13'),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    TermsAndConditionsUriEntity.new(
      uri: 'uri8',
      title: 'title0',
      type: UriContentType2::HTML,
      lang: 'lang6',
      effective_date: Date.iso8601('2016-03-13'),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  rewards_terms_and_conditions: RewardsTermsAndConditionsEntity2.new(
    reward_program_id: 'rewardProgramId8',
    uris: [
      TermsAndConditionsUriEntity.new(
        uri: 'uri8',
        title: 'title0',
        type: UriContentType2::HTML,
        lang: 'lang6',
        effective_date: Date.iso8601('2016-03-13'),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    base_earning: 'baseEarning6',
    bonus_earning: 'bonusEarning2',
    reward_type: RewardType1::CASHBACK,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  initial: DepositAccountTermsAndConditionsEntity3.new(
    effective_date: Date.iso8601('2016-03-13'),
    arbitration_provision: false,
    card_replacement_fee: 50.76,
    paper_statements_fee: 169.34,
    domestic_atm_fee: 162.52,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  current: DepositAccountTermsAndConditionsEntity1.new(
    effective_date: Date.iso8601('2016-03-13'),
    arbitration_provision: false,
    card_replacement_fee: 14.62,
    paper_statements_fee: 133.2,
    domestic_atm_fee: 126.38,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

