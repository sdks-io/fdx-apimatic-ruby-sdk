
# Employer Entity 1

The employer for the job/position

*This model accepts additional fields of type Object.*

## Structure

`EmployerEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `employer_id` | `String` | Optional | Provider's long-term persistent id for the employer<br><br>**Constraints**: *Maximum Length*: `256` |
| `name` | [`BusinessName2`](../../doc/models/business-name-2.md) | Required | The employer's name |
| `dbas` | `Array[String]` | Optional | Array of Doing Business As names for this employer |
| `tax_id` | `String` | Optional | Country specific Tax Id associated with this employer (FEIN in USA or BN in Canada) |
| `tax_id_country` | [`Iso3166CountryCode4`](../../doc/models/iso-3166-country-code-4.md) | Optional | Country originating the employer's taxId element |
| `contacts` | [`ContactsEntity1`](../../doc/models/contacts-entity-1.md) | Optional | Employer's various contact information |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
employer_entity1 = EmployerEntity1.new(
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
  tax_id_country: Iso3166CountryCode4::VE,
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
)
```

