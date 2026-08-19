
# Accounts Entity

An optionally paginated array of accounts

*This model accepts additional fields of type Object.*

## Structure

`AccountsEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Page keys for navigating result sets |
| `links` | [`PageMetadataLinks1`](../../doc/models/page-metadata-links-1.md) | Optional | Resource URLs for navigating result sets |
| `accounts` | Array[[Annuity Account entity](../../doc/models/annuity-account-entity.md) \| [Buy Now Pay Later Account entity](../../doc/models/buy-now-pay-later-account-entity.md) \| [Commercial Account entity](../../doc/models/commercial-account-entity.md) \| [Deposit Account entity](../../doc/models/deposit-account-entity.md) \| [Digital Wallet account entity](../../doc/models/digital-wallet-account-entity.md) \| [Insurance Account entity](../../doc/models/insurance-account-entity.md) \| [Investment Account entity](../../doc/models/investment-account-entity.md) \| [Line of Credit Account entity](../../doc/models/line-of-credit-account-entity.md) \| [Loan Account entity](../../doc/models/loan-account-entity.md)] \| nil | Optional | This is Array of a container for one-of cases. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
accounts_entity = AccountsEntity.new(
  page: PageMetadata.new(
    next_offset: 'nextOffset4',
    next_page_key: 'nextPageKey8',
    prev_offset: 'prevOffset0',
    previous_page_key: 'previousPageKey6',
    total_elements: 88,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  links: PageMetadataLinks1.new(
    mnext: HateoasLink1.new(
      href: 'href4',
      action: HttpActionType2::DELETE,
      rel: 'rel8',
      types: [
        ContentTypes::ENUM_APPLICATIONZIP
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    prev: HateoasLink2.new(
      href: 'href8',
      action: HttpActionType2::GET,
      rel: 'rel2',
      types: [
        ContentTypes::ENUM_APPLICATIONZIP
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  accounts: [
    AnnuityAccountEntity.new(
      earned_interest: InterestRateEntity10.new(
        rate: 186.4,
        rate_as_of: Date.iso8601('2016-03-13'),
        compounding_period: CompoundingPeriod3::ANNUALLY,
        prior_rate: 234.7,
        type: InterestRateType1::VARIABLE,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      payout_type: PayoutType2::DEFERRED,
      policy_product_type: PolicyProductType2::FIXED,
      payout_amount: 63.04,
      payout_mode: PayoutMode2::ANNUALLY,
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
      account_category: 'Annuity Account entity',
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
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    AnnuityAccountEntity.new(
      earned_interest: InterestRateEntity10.new(
        rate: 186.4,
        rate_as_of: Date.iso8601('2016-03-13'),
        compounding_period: CompoundingPeriod3::ANNUALLY,
        prior_rate: 234.7,
        type: InterestRateType1::VARIABLE,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      payout_type: PayoutType2::DEFERRED,
      policy_product_type: PolicyProductType2::FIXED,
      payout_amount: 63.04,
      payout_mode: PayoutMode2::ANNUALLY,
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
      account_category: 'Annuity Account entity',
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
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

