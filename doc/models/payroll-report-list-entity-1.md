
# Payroll Report List Entity 1

Array of PayrollReportList as a JSON response if not encrypted, or as the JSON payload which is encrypted for an application/jwt response

*This model accepts additional fields of type Object.*

## Structure

`PayrollReportListEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result_type` | [`ResultType1`](../../doc/models/result-type-1.md) | Optional | Indicates whether response array of `lightweight` payroll report summaries or of `detail` full payroll reports is being returned<br><br>**Default**: `ResultType1::LIGHTWEIGHT` |
| `summaries` | [`Array[PayrollReportSummaryEntity]`](../../doc/models/payroll-report-summary-entity.md) | Optional | Zero or more PayrollReportSummaries for lightweight response |
| `reports` | [`Array[PayrollReportEntity]`](../../doc/models/payroll-report-entity.md) | Optional | Zero or more PayrollReports, for details response |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payroll_report_list_entity1 = PayrollReportListEntity1.new(
  result_type: ResultType1::LIGHTWEIGHT,
  summaries: [
    PayrollReportSummaryEntity.new(
      report_id: 'reportId0',
      report_type: PayrollReportType1::VOE,
      generation_date: Date.iso8601('2016-03-13'),
      employee_name: IndividualName2.new(
        first: 'first4',
        middle: 'middle4',
        last: 'last2',
        suffix: 'suffix2',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      employer_name: BusinessName2.new(
        name1: 'name14',
        name2: 'name28',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      data_as_of: Date.iso8601('2016-03-13'),
      employee_id: 'employeeId6',
      employer_id: 'employerId4',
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
    ),
    PayrollReportSummaryEntity.new(
      report_id: 'reportId0',
      report_type: PayrollReportType1::VOE,
      generation_date: Date.iso8601('2016-03-13'),
      employee_name: IndividualName2.new(
        first: 'first4',
        middle: 'middle4',
        last: 'last2',
        suffix: 'suffix2',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      employer_name: BusinessName2.new(
        name1: 'name14',
        name2: 'name28',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      data_as_of: Date.iso8601('2016-03-13'),
      employee_id: 'employeeId6',
      employer_id: 'employerId4',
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
  ],
  reports: [
    PayrollReportEntity.new(
      report_id: 'reportId8',
      report_type: PayrollReportType1::VOE,
      generation_date: Date.iso8601('2016-03-13'),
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
        original_hire_date: Date.iso8601('2016-03-13'),
        most_recent_hire_date: Date.iso8601('2016-03-13'),
        end_date: Date.iso8601('2016-03-13'),
        supplemental_status: SupplementalStatus2::VACATION,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      data_as_of: Date.iso8601('2016-03-13'),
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
        )
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PayrollReportEntity.new(
      report_id: 'reportId8',
      report_type: PayrollReportType1::VOE,
      generation_date: Date.iso8601('2016-03-13'),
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
        original_hire_date: Date.iso8601('2016-03-13'),
        most_recent_hire_date: Date.iso8601('2016-03-13'),
        end_date: Date.iso8601('2016-03-13'),
        supplemental_status: SupplementalStatus2::VACATION,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      data_as_of: Date.iso8601('2016-03-13'),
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
        )
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PayrollReportEntity.new(
      report_id: 'reportId8',
      report_type: PayrollReportType1::VOE,
      generation_date: Date.iso8601('2016-03-13'),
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
        original_hire_date: Date.iso8601('2016-03-13'),
        most_recent_hire_date: Date.iso8601('2016-03-13'),
        end_date: Date.iso8601('2016-03-13'),
        supplemental_status: SupplementalStatus2::VACATION,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      data_as_of: Date.iso8601('2016-03-13'),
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

