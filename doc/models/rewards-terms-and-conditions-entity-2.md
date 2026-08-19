
# Rewards Terms and Conditions Entity 2

The PDFs or JSON data elements for the terms and conditions for the account's reward program (and reward categories, if any)

*This model accepts additional fields of type Object.*

## Structure

`RewardsTermsAndConditionsEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reward_program_id` | `String` | Optional | Long term persistent identity of the reward program<br><br>**Constraints**: *Maximum Length*: `256` |
| `uris` | [`Array[TermsAndConditionsUriEntity]`](../../doc/models/terms-and-conditions-uri-entity.md) | Optional | Static public-facing URIs which return the reward program's terms and conditions as PDF files or web content |
| `base_earning` | `String` | Optional | Rewards earned for base category transactions |
| `bonus_earning` | `String` | Optional | Rewards earned during bonus period |
| `reward_type` | [`RewardType1`](../../doc/models/reward-type-1.md) | Optional | The type of the reward balance - CASHBACK, MILES, POINTS |
| `minimum_redemption` | `String` | Optional | What minimum balance is required for initial redemption options |
| `points_expire` | `TrueClass \| FalseClass` | Optional | Whether earned rewards can expire |
| `expiration_rules` | `String` | Optional | What are the rules for rewards expiration |
| `forfeiture` | `String` | Optional | What are the rules for rewards forfeiture |
| `points_calculation` | `String` | Optional | Description of Points Calculation |
| `base_points_calculation` | `String` | Optional | Description of Base Points calculation |
| `travel_credit_rewards` | `String` | Optional | How to redeem Travel Credit Rewards |
| `cash_rewards` | `String` | Optional | How to redeem Cash Rewards |
| `gift_card_rewards` | `String` | Optional | How to redeem Gift Card Rewards |
| `ineligible` | `String` | Optional | What are the rules for transactions ineligible to earn points |
| `fi_attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | Array of Financial institution-specific attributes |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
rewards_terms_and_conditions_entity2 = RewardsTermsAndConditionsEntity2.new(
  reward_program_id: 'rewardProgramId4',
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
  base_earning: 'Earn 1.5 Base Points for every $1 spent on Net Purchase',
  bonus_earning: 'Earn additional 1.5 Bonus Points for every $1 spent on Net Purchase',
  reward_type: RewardType1::CASHBACK,
  minimum_redemption: 'Redemption options start at 2,500 Points',
  expiration_rules: 'Points do not expire',
  forfeiture: 'Points are subject to forfeiture due to closing of the card account',
  ineligible: 'Transaction and account fees are not eligible for rewards',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

