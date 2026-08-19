
# Base Terms and Conditions

Base type for initial and current terms and conditions for deposit and line of credit accounts

*This model accepts additional fields of type Object.*

## Structure

`BaseTermsAndConditions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `product_id` | `String` | Optional | Unique ID of the marketed product for which these are the Terms and Conditions<br><br>**Constraints**: *Maximum Length*: `256` |
| `uris` | [`Array[TermsAndConditionsUriEntity]`](../../doc/models/terms-and-conditions-uri-entity.md) | Optional | Static public-facing URIs which return initial or latest account terms and conditions as PDF files or web content |
| `rewards_terms_and_conditions` | [`RewardsTermsAndConditionsEntity2`](../../doc/models/rewards-terms-and-conditions-entity-2.md) | Optional | The PDFs or JSON data elements for the terms and conditions for the account's reward program (and reward categories, if any) |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
base_terms_and_conditions = BaseTermsAndConditions.new(
  product_id: 'productId6',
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
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

