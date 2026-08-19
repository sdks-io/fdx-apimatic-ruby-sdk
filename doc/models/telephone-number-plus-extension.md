
# Telephone Number plus Extension

A telephone number that can contain optional text for an arbitrary length telephone extension number

*This model accepts additional fields of type Object.*

## Structure

`TelephoneNumberPlusExtension`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`TelephoneNumberPurpose2`](../../doc/models/telephone-number-purpose-2.md) | Optional | Purpose of the phone number: HOME, BUSINESS, PERSONAL, FAX, or BOTH. BOTH indicates number is used for both HOME and BUSINESS purposes. `CELL` value is deprecated in v6.3, replaced as a `network` value |
| `country` | `String` | Optional | Country calling codes defined by ITU-T recommendations E.123 and E.164, such as '+1' for United States and Canada, see [List_of_country_calling_codes](https://en.wikipedia.org/wiki/List_of_country_calling_codes)<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `4`, *Pattern*: `^\+?[1-9][0-9]{0,2}$` |
| `number` | `String` | Optional | Telephone subscriber number defined by ITU-T recommendation E.164<br><br>**Constraints**: *Maximum Length*: `15`, *Pattern*: `\d+` |
| `network` | [`TelephoneNetwork`](../../doc/models/telephone-network.md) | Optional | The network technology used for this telephone. One of CELLULAR, LANDLINE, PAGER, SATELLITE, or VOIP |
| `primary` | `TrueClass \| FalseClass` | Optional | Whether this is the primary and first telephone number to call |
| `extension` | `String` | Optional | An arbitrary length telephone number extension |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
telephone_number_plus_extension = TelephoneNumberPlusExtension.new(
  type: TelephoneNumberPurpose2::HOME,
  country: 'country8',
  number: 'number2',
  network: TelephoneNetwork::CELLULAR,
  primary: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

