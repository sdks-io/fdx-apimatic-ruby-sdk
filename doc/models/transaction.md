
# Transaction

Financial transaction details not specific to an account category

*This model accepts additional fields of type Object.*

## Structure

`Transaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | Corresponds to AccountId in Account<br><br>**Constraints**: *Maximum Length*: `256` |
| `transaction_id` | `String` | Optional | Long term persistent identity of the transaction (unique to account)<br><br>**Constraints**: *Maximum Length*: `256` |
| `posted_timestamp` | `DateTime` | Optional | The date and time that the transaction was posted to the account. If not provided then TransactionTimestamp can be used as PostedTimeStamp |
| `transaction_timestamp` | `DateTime` | Optional | The date and time that the transaction was added to the server backend systems |
| `description` | `String` | Optional | The description of the transaction, such as information about a merchant's name or place of business in a manner that is user friendly and accessible to the customer. Detailed information on a payee, such as address, can be sent in `transactionPayee` |
| `transaction_payee` | [`TransactionPayeeEntity3`](../../doc/models/transaction-payee-entity-3.md) | Optional | The merchant or individual payee who was involved in the transaction |
| `debit_credit_memo` | [`DebitCreditMemo2`](../../doc/models/debit-credit-memo-2.md) | Optional | DEBIT, CREDIT, MEMO |
| `status` | [`TransactionStatus2`](../../doc/models/transaction-status-2.md) | Optional | PENDING, MEMO, POSTED, AUTHORIZATION |
| `amount` | `Float` | Optional | The amount of money in the account currency |
| `reward` | [`TransactionRewardEntity`](../../doc/models/transaction-reward-entity.md) | Optional | Rewards earned with this transaction. If data provider does not have rewards data available alongside full Transaction details, instead of including in full `/transactions` response this can be returned as part of `/reward-transactions` endpoint. Deprecated in v6.5 to be replaced by array property `rewards` in next major version v7.0 |
| `rewards` | [`Array[TransactionRewardEntity]`](../../doc/models/transaction-reward-entity.md) | Optional | Array of rewards earned or adjusted with this transaction. If data provider does not have rewards data available alongside full Transaction details, instead of including in full `/transactions` response this can be returned as part of `/reward-transactions` endpoint |
| `fi_attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | Array of FI-specific attributes |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | Links (unique to this transaction) used to retrieve full transaction details or images of checks or transaction receipts |
| `account_category` | `String` | Optional | - |
| `reference_transaction_id` | `String` | Optional | For reverse postings, the identity of the transaction being reversed. For the correction transaction, the identity of the reversing post. For credit card posting transactions, the identity of the authorization transaction<br><br>**Constraints**: *Maximum Length*: `256` |
| `card_number_display` | `String` | Optional | The payment card number (e.g. debit, credit or digital), suitably masked, used to originate the transaction. May differ from primary account number as a secondary or employee card or a one-time use number. This is an optional field and won't be returned for certain types of transactions such as cash or check deposits |
| `memo` | `String` | Optional | Secondary transaction description<br><br>**Constraints**: *Maximum Length*: `255` |
| `category` | `String` | Optional | High-level description of transaction category. Such as Transportation. The deprecated prior description was 'Transaction category, preferably MCC or SIC' |
| `sub_category` | `String` | Optional | Lower-level description of the transaction's sub-category. Such as Airfare. The deprecated prior description was 'Transaction category detail specifying the standard of the transaction category. For example, "MCC"' |
| `category_code` | `String` | Optional | Transaction category code from `MCC` or `SIC` codesets |
| `category_type` | [`CategoryType2`](../../doc/models/category-type-2.md) | Optional | Type of transaction category code, either `MCC` (Merchant Category Code) or `SIC` (Standard Industrial Classification) |
| `reference` | `String` | Optional | A tracking reference identifier |
| `remittance` | [`Remittance2`](../../doc/models/remittance-2.md) | Optional | Remittance details for the transaction |
| `foreign_amount` | `Float` | Optional | The amount of money in the foreign currency |
| `foreign_currency` | [`Iso4217CurrencyCode3`](../../doc/models/iso-4217-currency-code-3.md) | Optional | The ISO 4217 code of the foreign currency |
| `image_ids` | `Array[String]` | Optional | Array of Image Identifiers (unique to this transaction) used to retrieve Images of check or transaction receipt |
| `line_item` | [`Array[LineItemEntity]`](../../doc/models/line-item-entity.md) | Optional | Breakdown of the transaction details |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transaction = LoanTransactionEntity.new(
  transaction_type: LoanTransactionType2::LUMP_SUM_PAYMENT,
  payment_details: PaymentDetailsEntity1.new(
    principal_amount: 147.58,
    interest_amount: 32.1,
    insurance_amount: 96.02,
    escrow_amount: 117.32,
    pmi_amount: 250.6,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  account_id: 'accountId4',
  transaction_id: 'transactionId4',
  posted_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  transaction_timestamp: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  description: 'description6',
  account_category: 'Loan Transaction entity',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

