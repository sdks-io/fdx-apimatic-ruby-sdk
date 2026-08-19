
# Account Descriptor Entity

This descriptor provides minimal information about the account for use in lightweight arrays

*This model accepts additional fields of type Object.*

## Structure

`AccountDescriptorEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_category` | `String` | Optional | - |
| `account_id` | `String` | Optional | Long-term persistent identity of the account, though not an account number. This identity must be unique to the owning institution<br><br>**Constraints**: *Maximum Length*: `256` |
| `parent_account_id` | `String` | Optional | Long-term persistent identity of the parent account. This is used to group accounts<br><br>**Constraints**: *Maximum Length*: `256` |
| `error` | [`Error3`](../../doc/models/error-3.md) | Optional | Present if an error was encountered while retrieving this account |
| `account_type` | [`AccountType3`](../../doc/models/account-type-3.md) | Optional | Account type |
| `domicile` | [`DomicileEntity3`](../../doc/models/domicile-entity-3.md) | Optional | The country and region of the account's legal jurisdiction |
| `account_number` | `String` | Optional | Full account number for the end user for this account at the owning institution. If not masked this is sensitive data which should only be exchanged if encrypted. Deprecated with FDX v6.4, instead return through the `getAccountPaymentNetworks` operation as either `identifier` of `TOKENIZED_ACCOUNT_NUMBER` or as encrypted payload with `identifier` of `ACCOUNT_NUMBER` |
| `account_number_display` | `String` | Optional | Account display number for the end user's handle at the owning institution. This is to be displayed by the Interface Provider |
| `product_id` | `String` | Optional | Unique ID of the marketed product for this account<br><br>**Constraints**: *Maximum Length*: `256` |
| `product_name` | `String` | Optional | Marketed product name for this account. Used in UIs to assist in account selection |
| `nickname` | `String` | Optional | Name given by the user. Used in UIs to assist in account selection |
| `status` | [`AccountStatus3`](../../doc/models/account-status-3.md) | Optional | Account status. Suggested values are: OPEN, CLOSED, PENDINGOPEN, PENDINGCLOSE, PAID, DELINQUENT, NEGATIVECURRENTBALANCE, RESTRICTED |
| `description` | `String` | Optional | Description of account |
| `account_open_date` | `Date` | Optional | Account opening date |
| `account_close_date` | `Date` | Optional | Account closing date |
| `currency` | [`CurrencyEntity4`](../../doc/models/currency-entity-4.md) | Optional | Account currency |
| `data_clusters` | [`Array[DataCluster]`](../../doc/models/data-cluster.md) | Optional | An array of supported data cluster scopes for this account. I.e. ACCOUNT_DETAILED, TRANSACTIONS, STATEMENTS, REWARDS, etc. |
| `transfer_out_use_cases` | [`Array[TransferOutUseCase]`](../../doc/models/transfer-out-use-case.md) | Optional | Account-level outgoing-transfer use cases supported by this LIMITEDPURPOSECHECKING account, made available for lightweight account selection. This field does not describe payment rails, payment network identifiers, routing details, account numbers, tokenized account numbers, or transfer amount limits<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* |
| `fi_attributes` | [`Array[FiAttributeEntity]`](../../doc/models/fi-attribute-entity.md) | Optional | Array of Financial institution-specific attributes |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | Links (unique to this Account and consent) for the additional data APIs supported by Data Provider for this account and customer consent. A link's `rel` value can contain a data cluster or space-delimited list of data clusters which link to the referenced data type(s), for example:<br><br>* `ACCOUNT_DETAILED` - Link to the account's details via `/accounts/{accountId}`<br>* `PAYMENT_SUPPORT` - Link to the account's ID and bank ID for payments or transfers via `/accounts/{accountId}/payment-networks`<br>* `CUSTOMER_CONTACT` - Link to the account's customer contact details via `/accounts/{accountId}/contact`<br>* `TRANSACTIONS` - Link to the account's transactions list via `/accounts/{accountId}/transactions`<br>* `REWARDS` - Link to the account's reward program via `/reward-programs/{rewardProgramId}`<br>* `TRANSACTIONS REWARDS` - Specific link to the account's transaction rewards via `/accounts/{accountId}/reward-transactions`<br>* `STATEMENTS` - Link to the account's statements list via `/accounts/{accountId}/statements` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account_descriptor_entity = LoanAccountEntity.new(
  charged_interest: InterestRateEntity7.new(
    rate: 186.14,
    rate_as_of: Date.iso8601('2016-03-13'),
    compounding_period: CompoundingPeriod3::SEMIMONTHLY,
    prior_rate: 234.96,
    type: InterestRateType1::FIXED,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  annual_percentage_rate: 224.42,
  balance_as_of: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  principal_balance: 32.64,
  escrow_balance: 61.1,
  line_of_business: 'lineOfBusiness8',
  line_of_business_type: LineOfBusinessType2::OTHER,
  routing_transit_number: 'routingTransitNumber0',
  balance_type: BalanceType2::ASSET,
  contact: AccountContactEntity.new(
    emails: [
      'emails1',
      'emails2',
      'emails3'
    ],
    addresses: [
      DeliveryAddress.new(
        line1: 'line16',
        line2: 'line28',
        line3: 'line36',
        city: 'city4',
        region: 'region0',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      DeliveryAddress.new(
        line1: 'line16',
        line2: 'line28',
        line3: 'line36',
        city: 'city4',
        region: 'region0',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      DeliveryAddress.new(
        line1: 'line16',
        line2: 'line28',
        line3: 'line36',
        city: 'city4',
        region: 'region0',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    telephones: [
      TelephoneNumberPlusExtension.new(
        type: TelephoneNumberPurpose2::HOME,
        country: 'country0',
        number: 'number4',
        network: TelephoneNetwork::PAGER,
        primary: false,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      TelephoneNumberPlusExtension.new(
        type: TelephoneNumberPurpose2::HOME,
        country: 'country0',
        number: 'number4',
        network: TelephoneNetwork::PAGER,
        primary: false,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    holders: [
      AccountHolderEntity.new(
        emails: [
          'emails5',
          'emails6'
        ],
        addresses: [
          DeliveryAddress.new(
            line1: 'line16',
            line2: 'line28',
            line3: 'line36',
            city: 'city4',
            region: 'region0',
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          DeliveryAddress.new(
            line1: 'line16',
            line2: 'line28',
            line3: 'line36',
            city: 'city4',
            region: 'region0',
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        telephones: [
          TelephoneNumberPlusExtension.new(
            type: TelephoneNumberPurpose2::HOME,
            country: 'country0',
            number: 'number4',
            network: TelephoneNetwork::PAGER,
            primary: false,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        date_of_birth: Date.iso8601('2016-03-13'),
        tax_id: 'taxId2',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      AccountHolderEntity.new(
        emails: [
          'emails5',
          'emails6'
        ],
        addresses: [
          DeliveryAddress.new(
            line1: 'line16',
            line2: 'line28',
            line3: 'line36',
            city: 'city4',
            region: 'region0',
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          DeliveryAddress.new(
            line1: 'line16',
            line2: 'line28',
            line3: 'line36',
            city: 'city4',
            region: 'region0',
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        telephones: [
          TelephoneNumberPlusExtension.new(
            type: TelephoneNumberPurpose2::HOME,
            country: 'country0',
            number: 'number4',
            network: TelephoneNetwork::PAGER,
            primary: false,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        date_of_birth: Date.iso8601('2016-03-13'),
        tax_id: 'taxId2',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  account_id: 'accountId6',
  parent_account_id: 'parentAccountId4',
  error: Error3.new(
    code: 'code2',
    message: 'message4',
    debug_message: 'debugMessage4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  account_type: AccountType3::CHECKING,
  account_open_date: Date.iso8601('2021-07-15'),
  account_close_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

