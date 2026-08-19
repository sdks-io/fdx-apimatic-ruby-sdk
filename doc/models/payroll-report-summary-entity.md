
# Payroll Report Summary Entity

The list of payroll reports for an employee

*This model accepts additional fields of type Object.*

## Structure

`PayrollReportSummaryEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `report_id` | `String` | Required | The report identification number<br><br>**Constraints**: *Maximum Length*: `256` |
| `report_type` | [`PayrollReportType1`](../../doc/models/payroll-report-type-1.md) | Required | The type of report |
| `generation_date` | `Date` | Required | The generation date of the report |
| `data_as_of` | `Date` | Optional | The data in the report is as of this date |
| `employee_id` | `String` | Optional | Provider's long-term persistent id for the employee<br><br>**Constraints**: *Maximum Length*: `256` |
| `employee_name` | [`IndividualName2`](../../doc/models/individual-name-2.md) | Required | Employee's full name |
| `employer_id` | `String` | Optional | The employer for this report<br><br>**Constraints**: *Maximum Length*: `256` |
| `employer_name` | [`BusinessName2`](../../doc/models/business-name-2.md) | Required | The employer's name |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | Links to retrieve this payroll report, or to invoke related APIs |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payroll_report_summary_entity = PayrollReportSummaryEntity.new(
  report_id: 'reportId8',
  report_type: PayrollReportType1::VOE,
  generation_date: Date.iso8601('2021-07-15'),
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
  data_as_of: Date.iso8601('2021-07-15'),
  employee_id: 'employeeId4',
  employer_id: 'employerId2',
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

