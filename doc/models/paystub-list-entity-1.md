
# Paystub List Entity 1

Array of PaystubList as a JSON response if not encrypted, or as the JSON payload which is encrypted for an application/jwt response

*This model accepts additional fields of type Object.*

## Structure

`PaystubListEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | [`PageMetadata`](../../doc/models/page-metadata.md) | Optional | Page keys for navigating result sets |
| `links` | [`PageMetadataLinks1`](../../doc/models/page-metadata-links-1.md) | Optional | Resource URLs for navigating result sets |
| `paystubs` | [`Array[PaystubEntity]`](../../doc/models/paystub-entity.md) | Optional | Zero or more Paystubs found within the startTime to endTime range |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
paystub_list_entity1 = PaystubListEntity1.new(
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
  paystubs: [
    PaystubEntity.new(
      employee: EmployeeEntity1.new(
        name: IndividualName2.new(
          first: 'first6',
          middle: 'middle6',
          last: 'last0',
          suffix: 'suffix0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        emails: [
          'emails7'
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
        date_of_birth: Date.iso8601('2016-03-13'),
        tax_id: 'taxId4',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      employer: EmployerEntity1.new(
        name: BusinessName2.new(
          name1: 'name10',
          name2: 'name24',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        employer_id: 'employerId2',
        dbas: [
          'dbas1'
        ],
        tax_id: 'taxId8',
        tax_id_country: Iso3166CountryCode4::SK,
        contacts: ContactsEntity1.new(
          emails: [
            'emails7',
            'emails8',
            'emails9'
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
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      pay_period: PayPeriod.new(
        pay_date: Date.iso8601('2016-03-13'),
        end_date: Date.iso8601('2016-03-13'),
        start_date: Date.iso8601('2016-03-13'),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      payroll_frequency: PayrollFrequencyType1::SEMI_MONTHLY,
      gross_pay: PayAmount1.new(
        amount: 145.98,
        currency: Iso4217CurrencyCode7::GYD,
        name: 'name6',
        year_to_date: 217.26,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      net_pay: PayAmount2.new(
        amount: 9.88,
        currency: Iso4217CurrencyCode7::VND,
        name: 'name0',
        year_to_date: 117.12,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      withholding: PayPeriodWithholding.new(
        tax_filing_status: 'taxFilingStatus4',
        country: Iso3166CountryCode5::BI,
        federal_withholdings: [
          FederalTaxWithholding.new(
            amount: 249.68,
            name: 'name6',
            currency: Iso4217CurrencyCode7::XAF,
            year_to_date: 142.44,
            percent: 200,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          FederalTaxWithholding.new(
            amount: 249.68,
            name: 'name6',
            currency: Iso4217CurrencyCode7::XAF,
            year_to_date: 142.44,
            percent: 200,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          FederalTaxWithholding.new(
            amount: 249.68,
            name: 'name6',
            currency: Iso4217CurrencyCode7::XAF,
            year_to_date: 142.44,
            percent: 200,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        regional_withholdings: [
          RegionalTaxWithholding.new(
            amount: 1.86,
            name: 'name2',
            region: 'region8',
            currency: Iso4217CurrencyCode7::LYD,
            year_to_date: 109.1,
            locality: 'locality8',
            percent: 204.46,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          RegionalTaxWithholding.new(
            amount: 1.86,
            name: 'name2',
            region: 'region8',
            currency: Iso4217CurrencyCode7::LYD,
            year_to_date: 109.1,
            locality: 'locality8',
            percent: 204.46,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          RegionalTaxWithholding.new(
            amount: 1.86,
            name: 'name2',
            region: 'region8',
            currency: Iso4217CurrencyCode7::LYD,
            year_to_date: 109.1,
            locality: 'locality8',
            percent: 204.46,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      paystub_id: 'paystubId4',
      data_as_of: Date.iso8601('2016-03-13'),
      source: PaystubSource2::EMPLOYER,
      other_frequency: 'otherFrequency6',
      earnings: [
        EarningComponent.new(
          amount: 10.54,
          currency: Iso4217CurrencyCode7::CRC,
          name: 'name2',
          year_to_date: 96.7,
          rate: 227.58,
          rate_type: PayrollRateType1::HOURLY,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        EarningComponent.new(
          amount: 10.54,
          currency: Iso4217CurrencyCode7::CRC,
          name: 'name2',
          year_to_date: 96.7,
          rate: 227.58,
          rate_type: PayrollRateType1::HOURLY,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PaystubEntity.new(
      employee: EmployeeEntity1.new(
        name: IndividualName2.new(
          first: 'first6',
          middle: 'middle6',
          last: 'last0',
          suffix: 'suffix0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        emails: [
          'emails7'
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
        date_of_birth: Date.iso8601('2016-03-13'),
        tax_id: 'taxId4',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      employer: EmployerEntity1.new(
        name: BusinessName2.new(
          name1: 'name10',
          name2: 'name24',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        employer_id: 'employerId2',
        dbas: [
          'dbas1'
        ],
        tax_id: 'taxId8',
        tax_id_country: Iso3166CountryCode4::SK,
        contacts: ContactsEntity1.new(
          emails: [
            'emails7',
            'emails8',
            'emails9'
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
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      pay_period: PayPeriod.new(
        pay_date: Date.iso8601('2016-03-13'),
        end_date: Date.iso8601('2016-03-13'),
        start_date: Date.iso8601('2016-03-13'),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      payroll_frequency: PayrollFrequencyType1::SEMI_MONTHLY,
      gross_pay: PayAmount1.new(
        amount: 145.98,
        currency: Iso4217CurrencyCode7::GYD,
        name: 'name6',
        year_to_date: 217.26,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      net_pay: PayAmount2.new(
        amount: 9.88,
        currency: Iso4217CurrencyCode7::VND,
        name: 'name0',
        year_to_date: 117.12,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      withholding: PayPeriodWithholding.new(
        tax_filing_status: 'taxFilingStatus4',
        country: Iso3166CountryCode5::BI,
        federal_withholdings: [
          FederalTaxWithholding.new(
            amount: 249.68,
            name: 'name6',
            currency: Iso4217CurrencyCode7::XAF,
            year_to_date: 142.44,
            percent: 200,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          FederalTaxWithholding.new(
            amount: 249.68,
            name: 'name6',
            currency: Iso4217CurrencyCode7::XAF,
            year_to_date: 142.44,
            percent: 200,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          FederalTaxWithholding.new(
            amount: 249.68,
            name: 'name6',
            currency: Iso4217CurrencyCode7::XAF,
            year_to_date: 142.44,
            percent: 200,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        regional_withholdings: [
          RegionalTaxWithholding.new(
            amount: 1.86,
            name: 'name2',
            region: 'region8',
            currency: Iso4217CurrencyCode7::LYD,
            year_to_date: 109.1,
            locality: 'locality8',
            percent: 204.46,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          RegionalTaxWithholding.new(
            amount: 1.86,
            name: 'name2',
            region: 'region8',
            currency: Iso4217CurrencyCode7::LYD,
            year_to_date: 109.1,
            locality: 'locality8',
            percent: 204.46,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          RegionalTaxWithholding.new(
            amount: 1.86,
            name: 'name2',
            region: 'region8',
            currency: Iso4217CurrencyCode7::LYD,
            year_to_date: 109.1,
            locality: 'locality8',
            percent: 204.46,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      paystub_id: 'paystubId4',
      data_as_of: Date.iso8601('2016-03-13'),
      source: PaystubSource2::EMPLOYER,
      other_frequency: 'otherFrequency6',
      earnings: [
        EarningComponent.new(
          amount: 10.54,
          currency: Iso4217CurrencyCode7::CRC,
          name: 'name2',
          year_to_date: 96.7,
          rate: 227.58,
          rate_type: PayrollRateType1::HOURLY,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        EarningComponent.new(
          amount: 10.54,
          currency: Iso4217CurrencyCode7::CRC,
          name: 'name2',
          year_to_date: 96.7,
          rate: 227.58,
          rate_type: PayrollRateType1::HOURLY,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PaystubEntity.new(
      employee: EmployeeEntity1.new(
        name: IndividualName2.new(
          first: 'first6',
          middle: 'middle6',
          last: 'last0',
          suffix: 'suffix0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        emails: [
          'emails7'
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
        date_of_birth: Date.iso8601('2016-03-13'),
        tax_id: 'taxId4',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      employer: EmployerEntity1.new(
        name: BusinessName2.new(
          name1: 'name10',
          name2: 'name24',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        employer_id: 'employerId2',
        dbas: [
          'dbas1'
        ],
        tax_id: 'taxId8',
        tax_id_country: Iso3166CountryCode4::SK,
        contacts: ContactsEntity1.new(
          emails: [
            'emails7',
            'emails8',
            'emails9'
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
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      pay_period: PayPeriod.new(
        pay_date: Date.iso8601('2016-03-13'),
        end_date: Date.iso8601('2016-03-13'),
        start_date: Date.iso8601('2016-03-13'),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      payroll_frequency: PayrollFrequencyType1::SEMI_MONTHLY,
      gross_pay: PayAmount1.new(
        amount: 145.98,
        currency: Iso4217CurrencyCode7::GYD,
        name: 'name6',
        year_to_date: 217.26,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      net_pay: PayAmount2.new(
        amount: 9.88,
        currency: Iso4217CurrencyCode7::VND,
        name: 'name0',
        year_to_date: 117.12,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      withholding: PayPeriodWithholding.new(
        tax_filing_status: 'taxFilingStatus4',
        country: Iso3166CountryCode5::BI,
        federal_withholdings: [
          FederalTaxWithholding.new(
            amount: 249.68,
            name: 'name6',
            currency: Iso4217CurrencyCode7::XAF,
            year_to_date: 142.44,
            percent: 200,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          FederalTaxWithholding.new(
            amount: 249.68,
            name: 'name6',
            currency: Iso4217CurrencyCode7::XAF,
            year_to_date: 142.44,
            percent: 200,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          FederalTaxWithholding.new(
            amount: 249.68,
            name: 'name6',
            currency: Iso4217CurrencyCode7::XAF,
            year_to_date: 142.44,
            percent: 200,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        regional_withholdings: [
          RegionalTaxWithholding.new(
            amount: 1.86,
            name: 'name2',
            region: 'region8',
            currency: Iso4217CurrencyCode7::LYD,
            year_to_date: 109.1,
            locality: 'locality8',
            percent: 204.46,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          RegionalTaxWithholding.new(
            amount: 1.86,
            name: 'name2',
            region: 'region8',
            currency: Iso4217CurrencyCode7::LYD,
            year_to_date: 109.1,
            locality: 'locality8',
            percent: 204.46,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          RegionalTaxWithholding.new(
            amount: 1.86,
            name: 'name2',
            region: 'region8',
            currency: Iso4217CurrencyCode7::LYD,
            year_to_date: 109.1,
            locality: 'locality8',
            percent: 204.46,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          )
        ],
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      paystub_id: 'paystubId4',
      data_as_of: Date.iso8601('2016-03-13'),
      source: PaystubSource2::EMPLOYER,
      other_frequency: 'otherFrequency6',
      earnings: [
        EarningComponent.new(
          amount: 10.54,
          currency: Iso4217CurrencyCode7::CRC,
          name: 'name2',
          year_to_date: 96.7,
          rate: 227.58,
          rate_type: PayrollRateType1::HOURLY,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        EarningComponent.new(
          amount: 10.54,
          currency: Iso4217CurrencyCode7::CRC,
          name: 'name2',
          year_to_date: 96.7,
          rate: 227.58,
          rate_type: PayrollRateType1::HOURLY,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        )
      ],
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

