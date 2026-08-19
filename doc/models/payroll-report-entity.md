
# Payroll Report Entity

An employee's Payroll Report

*This model accepts additional fields of type Object.*

## Structure

`PayrollReportEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `report_id` | `String` | Required | The report identification number<br><br>**Constraints**: *Maximum Length*: `256` |
| `report_type` | [`PayrollReportType1`](../../doc/models/payroll-report-type-1.md) | Required | The type of report |
| `generation_date` | `Date` | Required | The generation date of the report |
| `data_as_of` | `Date` | Optional | The data in the report is as of this date |
| `employee` | [`EmployeeEntity1`](../../doc/models/employee-entity-1.md) | Required | The employee |
| `employment` | [`Employment1`](../../doc/models/employment-1.md) | Required | The employee's employment |
| `incomes` | [`Array[Income]`](../../doc/models/income.md) | Optional | The employee's year to date income amounts for current and previous years omitted for Verification of Employment requests (VOE), included for Verification of Income and Employment requests (VOI / VOIE) |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | Links to retrieve this payroll report, or to invoke related APIs |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payroll_report_entity = PayrollReportEntity.new(
  report_id: 'reportId8',
  report_type: PayrollReportType1::VOE,
  generation_date: Date.iso8601('2021-07-15'),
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
    date_of_birth: Date.iso8601('2021-07-15'),
    tax_id: 'taxId4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  employment: Employment1.new(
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
    status: ActiveInactiveStatus2::ACTIVE,
    job_title: 'jobTitle6',
    original_hire_date: Date.iso8601('2021-07-15'),
    most_recent_hire_date: Date.iso8601('2021-07-15'),
    end_date: Date.iso8601('2021-07-15'),
    supplemental_status: SupplementalStatus2::VACATION,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  data_as_of: Date.iso8601('2021-07-15'),
  incomes: [
    Income.new(
      payroll_frequency: PayrollFrequencyType1::EVERY_4_WEEKS,
      base_rate: BasePayrollRate1.new(
        rate: MonetaryAmount6.new(
          amount: 238.12,
          currency: Iso4217CurrencyCode7::NAD,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        rate_type: PayrollRateType3::BI_WEEKLY,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      other_frequency: 'otherFrequency0',
      latest_pay_date: Date.iso8601('2016-03-13'),
      latest_pay_period_end_date: Date.iso8601('2016-03-13'),
      annual_pay: AnnualPaymentAmounts1.new(
        year: 218,
        gross_pay: PaymentAmounts2.new(
          total: MonetaryAmount9.new(
            amount: 71.32,
            currency: Iso4217CurrencyCode7::KMF,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          base: MonetaryAmount1.new(
            amount: 221.48,
            currency: Iso4217CurrencyCode7::NOK,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          bonus: MonetaryAmount2.new(
            amount: 28.78,
            currency: Iso4217CurrencyCode7::CNY,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          commission: MonetaryAmount3.new(
            amount: 19.08,
            currency: Iso4217CurrencyCode7::WST,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          overtime: MonetaryAmount4.new(
            amount: 44.08,
            currency: Iso4217CurrencyCode7::MXV,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          other_earnings: [
            PayAmount.new(
              amount: 117.02,
              currency: Iso4217CurrencyCode7::JOD,
              name: 'name0',
              year_to_date: 9.78,
              additional_properties: {
                'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
              }
            ),
            PayAmount.new(
              amount: 117.02,
              currency: Iso4217CurrencyCode7::JOD,
              name: 'name0',
              year_to_date: 9.78,
              additional_properties: {
                'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
              }
            )
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        net_pay: MonetaryAmount5.new(
          amount: 9.88,
          currency: Iso4217CurrencyCode7::VND,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Income.new(
      payroll_frequency: PayrollFrequencyType1::EVERY_4_WEEKS,
      base_rate: BasePayrollRate1.new(
        rate: MonetaryAmount6.new(
          amount: 238.12,
          currency: Iso4217CurrencyCode7::NAD,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        rate_type: PayrollRateType3::BI_WEEKLY,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      other_frequency: 'otherFrequency0',
      latest_pay_date: Date.iso8601('2016-03-13'),
      latest_pay_period_end_date: Date.iso8601('2016-03-13'),
      annual_pay: AnnualPaymentAmounts1.new(
        year: 218,
        gross_pay: PaymentAmounts2.new(
          total: MonetaryAmount9.new(
            amount: 71.32,
            currency: Iso4217CurrencyCode7::KMF,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          base: MonetaryAmount1.new(
            amount: 221.48,
            currency: Iso4217CurrencyCode7::NOK,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          bonus: MonetaryAmount2.new(
            amount: 28.78,
            currency: Iso4217CurrencyCode7::CNY,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          commission: MonetaryAmount3.new(
            amount: 19.08,
            currency: Iso4217CurrencyCode7::WST,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          overtime: MonetaryAmount4.new(
            amount: 44.08,
            currency: Iso4217CurrencyCode7::MXV,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          other_earnings: [
            PayAmount.new(
              amount: 117.02,
              currency: Iso4217CurrencyCode7::JOD,
              name: 'name0',
              year_to_date: 9.78,
              additional_properties: {
                'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
              }
            ),
            PayAmount.new(
              amount: 117.02,
              currency: Iso4217CurrencyCode7::JOD,
              name: 'name0',
              year_to_date: 9.78,
              additional_properties: {
                'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
              }
            )
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        net_pay: MonetaryAmount5.new(
          amount: 9.88,
          currency: Iso4217CurrencyCode7::VND,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Income.new(
      payroll_frequency: PayrollFrequencyType1::EVERY_4_WEEKS,
      base_rate: BasePayrollRate1.new(
        rate: MonetaryAmount6.new(
          amount: 238.12,
          currency: Iso4217CurrencyCode7::NAD,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        rate_type: PayrollRateType3::BI_WEEKLY,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      other_frequency: 'otherFrequency0',
      latest_pay_date: Date.iso8601('2016-03-13'),
      latest_pay_period_end_date: Date.iso8601('2016-03-13'),
      annual_pay: AnnualPaymentAmounts1.new(
        year: 218,
        gross_pay: PaymentAmounts2.new(
          total: MonetaryAmount9.new(
            amount: 71.32,
            currency: Iso4217CurrencyCode7::KMF,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          base: MonetaryAmount1.new(
            amount: 221.48,
            currency: Iso4217CurrencyCode7::NOK,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          bonus: MonetaryAmount2.new(
            amount: 28.78,
            currency: Iso4217CurrencyCode7::CNY,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          commission: MonetaryAmount3.new(
            amount: 19.08,
            currency: Iso4217CurrencyCode7::WST,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          overtime: MonetaryAmount4.new(
            amount: 44.08,
            currency: Iso4217CurrencyCode7::MXV,
            additional_properties: {
              'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
            }
          ),
          other_earnings: [
            PayAmount.new(
              amount: 117.02,
              currency: Iso4217CurrencyCode7::JOD,
              name: 'name0',
              year_to_date: 9.78,
              additional_properties: {
                'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
              }
            ),
            PayAmount.new(
              amount: 117.02,
              currency: Iso4217CurrencyCode7::JOD,
              name: 'name0',
              year_to_date: 9.78,
              additional_properties: {
                'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
              }
            )
          ],
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        net_pay: MonetaryAmount5.new(
          amount: 9.88,
          currency: Iso4217CurrencyCode7::VND,
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  links: [
    HateoasLink.new(
      href: 'href6',
      action: HttpActionType2::PATCH,
      rel: 'rel0',
      types: [
        ContentTypes::ENUM_APPLICATIONZIP,
        ContentTypes::ENUM_IMAGEGIF
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    HateoasLink.new(
      href: 'href6',
      action: HttpActionType2::PATCH,
      rel: 'rel0',
      types: [
        ContentTypes::ENUM_APPLICATIONZIP,
        ContentTypes::ENUM_IMAGEGIF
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

