
# Employee Entity

Represents an employee

*This model accepts additional fields of type Object.*

## Structure

`EmployeeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emails` | `Array[String]` | Optional | Array of the contact email addresses |
| `addresses` | [`Array[DeliveryAddress]`](../../doc/models/delivery-address.md) | Optional | Array of the contact physical addresses |
| `telephones` | [`Array[TelephoneNumberPlusExtension]`](../../doc/models/telephone-number-plus-extension.md) | Optional | Array of the contact telephone numbers, with extension if any |
| `date_of_birth` | `Date` | Optional | The person's date of birth |
| `tax_id` | `String` | Optional | Country specific Tax Id associated with this customer. Masked as last four, e.g. xxx-xx-0123, or passed in encrypted payload. (SIN or NAS in Canada, SSN or TIN in US, etc.) |
| `tax_id_country` | [`Iso3166CountryCode2`](../../doc/models/iso-3166-country-code-2.md) | Optional | Country originating the Customer's taxId element |
| `government_id` | `String` | Optional | A federal (such as passport) or state (such as driver's license) issued identifier |
| `employee_id` | `String` | Optional | Provider's long-term persistent id for the employee<br><br>**Constraints**: *Maximum Length*: `256` |
| `name` | [`IndividualName2`](../../doc/models/individual-name-2.md) | Required | Employee's full name |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
employee_entity = EmployeeEntity.new(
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
  tax_id: 'taxId0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

