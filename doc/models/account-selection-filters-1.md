
# Account Selection Filters 1

Optional filters indicating which account constraints are eligible for, or required by, the Data Recipient for authorization

*This model accepts additional fields of type Object.*

## Structure

`AccountSelectionFilters1`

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
account_selection_filters1 = AccountSelectionFilters1.new(
  account_types: [
    AccountType::DIGITALWALLET,
    AccountType::ESCROW
  ],
  account_categories: [
    AccountCategoryType::LOC_ACCOUNT
  ],
  cardinality: CardinalityFilterType2::MULTIPLE,
  lines_of_business: [
    LineOfBusinessType::OTHER,
    LineOfBusinessType::SMALL_BUSINESS,
    LineOfBusinessType::COMMERCIAL
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

