
# Account Selection Filters

Set of optional filters indicating which account constraints are eligible for, or required by, the Data Recipient for authorization, If any are present, the Data Provider SHOULD restrict account selection to only accounts matching the provided values

*This model accepts additional fields of type Object.*

## Structure

`AccountSelectionFilters`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_types` | [`Array[AccountType]`](../../doc/models/account-type.md) | Optional | Optional array of account types eligible for selection during authorization. If present, the Data Provider SHOULD restrict account selection to only accounts matching one of the provided values. See corresponding parameter at `./fdxapi.components.yaml#/components/parameters/AccountTypesQuery` |
| `account_categories` | [`Array[AccountCategoryType]`](../../doc/models/account-category-type.md) | Optional | Optional array of account categories eligible for selection during authorization. If present, the Data Provider SHOULD restrict account selection to only accounts matching one of the provided values. See corresponding parameter at `./fdxapi.components.yaml#/components/parameters/AccountCategoriesQuery` |
| `cardinality` | [`CardinalityFilterType2`](../../doc/models/cardinality-filter-type-2.md) | Optional | Optional selection constraint defining the number of accounts that may or must be selected by customer during authorization. If present, the Data Provider SHOULD restrict account selection to number of accounts matching the provided value. Possible values `SINGLE`, `MULTIPLE`, or `ALL`. See corresponding parameter at `./fdxapi.components.yaml#/components/parameters/CardinalityQuery` |
| `lines_of_business` | [`Array[LineOfBusinessType]`](../../doc/models/line-of-business-type.md) | Optional | Optional filter indicating which line of business accounts are eligible for authorization. Expected values are CONSUMER, SMALL_BUSINESS, and/or COMMERCIAL. (LOB type OTHER wouldn't restrict account selections.) If present, the Data Provider SHOULD restrict account selection to only accounts in one of the provided business types. See corresponding parameter at `./fdxapi.components.yaml#/components/parameters/LinesOfBusinessQuery` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account_selection_filters = AccountSelectionFilters.new(
  account_types: [
    AccountType::TDA
  ],
  account_categories: [
    AccountCategoryType::DEPOSIT_ACCOUNT,
    AccountCategoryType::DIGITAL_WALLET
  ],
  cardinality: CardinalityFilterType2::ALL,
  lines_of_business: [
    LineOfBusinessType::OTHER,
    LineOfBusinessType::SMALL_BUSINESS
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

