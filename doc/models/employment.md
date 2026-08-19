
# Employment

Provides a person's employment details

*This model accepts additional fields of type Object.*

## Structure

`Employment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `employer` | [`EmployerEntity1`](../../doc/models/employer-entity-1.md) | Required | The employer for the job/position |
| `job_title` | `String` | Optional | The title of the job/position |
| `original_hire_date` | `Date` | Optional | The date when employee joined for the first time |
| `most_recent_hire_date` | `Date` | Optional | The date when employee re-joined most recently |
| `end_date` | `Date` | Optional | The employment end date |
| `status` | [`ActiveInactiveStatus2`](../../doc/models/active-inactive-status-2.md) | Required | The employee's employment status, ACTIVE or INACTIVE |
| `supplemental_status` | [`SupplementalStatus2`](../../doc/models/supplemental-status-2.md) | Optional | Supplemental detail of employee's employment status |
| `type` | [`EmploymentType2`](../../doc/models/employment-type-2.md) | Optional | The employee's employment type, CONTRACTED, FULL-TIME, OTHER, PART-TIME, SEASONAL, TEMPORARY |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
employment = Employment.new(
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
)
```

