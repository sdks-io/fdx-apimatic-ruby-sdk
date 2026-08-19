
# Paystub Entity

An employee's paystub

*This model accepts additional fields of type Object.*

## Structure

`PaystubEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paystub_id` | `String` | Optional | The paystub identification number, if any. This can be any ID which the data provider creates specific to the consenting person's paystub, perhaps simply the pay date as a string optionally followed by a sequence number: "2024-09-30-01". Need only be unique within the current employee's consent / token, according to data provider's preference<br><br>**Constraints**: *Maximum Length*: `256` |
| `data_as_of` | `Date` | Optional | The data on the paystub is as of this date |
| `source` | [`PaystubSource2`](../../doc/models/paystub-source-2.md) | Optional | The original source of the paystub data |
| `employee` | [`EmployeeEntity1`](../../doc/models/employee-entity-1.md) | Required | The employee |
| `employer` | [`EmployerEntity1`](../../doc/models/employer-entity-1.md) | Required | The employer for the job/position |
| `pay_period` | [`PayPeriod`](../../doc/models/pay-period.md) | Required | The date range and payment date for this paystub |
| `payroll_frequency` | [`PayrollFrequencyType1`](../../doc/models/payroll-frequency-type-1.md) | Required | The frequency of payments. In pay period length order, one of DAILY, WEEKLY, BI-WEEKLY, SEMI-MONTHLY, EVERY 2.6 WEEKS, EVERY 4 WEEKS, MONTHLY, EVERY 5.2 WEEKS, QUARTERLY, SEMI-ANNUALLY, ANNUALLY, OTHER |
| `other_frequency` | `String` | Optional | Description of the frequency, required if specified as OTHER |
| `gross_pay` | [`PayAmount1`](../../doc/models/pay-amount-1.md) | Required | Gross pay and year-to-date amounts and currency for this paystub |
| `net_pay` | [`PayAmount2`](../../doc/models/pay-amount-2.md) | Required | Net pay and year-to-date amounts and currency for this paystub |
| `withholding` | [`PayPeriodWithholding`](../../doc/models/pay-period-withholding.md) | Required | National, regional and local tax withholdings |
| `earnings` | [`Array[EarningComponent]`](../../doc/models/earning-component.md) | Optional | All the earning components for this pay period |
| `deductions` | [`Array[PayAmount]`](../../doc/models/pay-amount.md) | Optional | All the named deductions for this pay period, with pay period and year-to-date amounts and currency. Common names to use for deductions are Retirement, Medical, Dental, Vision, Garnishment, and Other Miscellaneous |
| `payment_details` | [`Array[PaymentDetail]`](../../doc/models/payment-detail.md) | Optional | The detailed splits of this payment between checks/cheques and/or deposits |
| `disclaimers` | `Array[String]` | Optional | All the disclaimer notes for this pay period |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | Links to retrieve the PDF for this paystub, or to invoke related APIs |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
paystub_entity = PaystubEntity.new(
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
    pay_date: Date.iso8601('2021-07-15'),
    end_date: Date.iso8601('2021-07-15'),
    start_date: Date.iso8601('2021-07-15'),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payroll_frequency: PayrollFrequencyType1::EVERY_4_WEEKS,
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
  paystub_id: 'paystubId0',
  data_as_of: Date.iso8601('2021-07-15'),
  source: PaystubSource2::EMPLOYER,
  other_frequency: 'otherFrequency2',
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
```

