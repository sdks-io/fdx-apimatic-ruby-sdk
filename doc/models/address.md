
# Address

U.S. domestic address or a foreign address with country other than 'US'

*This model accepts additional fields of type Object.*

## Structure

`Address`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `line_1` | `String` | Optional | Address line 1<br><br>**Constraints**: *Maximum Length*: `64` |
| `line_2` | `String` | Optional | Address line 2<br><br>**Constraints**: *Maximum Length*: `64` |
| `line_3` | `String` | Optional | Address line 3<br><br>**Constraints**: *Maximum Length*: `64` |
| `city` | `String` | Optional | City<br><br>**Constraints**: *Maximum Length*: `64` |
| `region` | `String` | Optional | State, Province, Territory, Canton or Prefecture. From [Universal Postal Union](https://www.upu.int/en/Postal-Solutions/Programmes-Services/Addressing-Solutions#addressing-s42-standard) as of 2-26-2020, [S42 International Address Standards](https://www.upu.int/UPU/media/upu/documents/PostCode/S42_International-Addressing-Standards.pdf). For U.S. addresses can be a 2-character code from `StateCode`. For Canadian addresses can be a 2-character code from `ProvinceTerritoryCode`<br><br>**Constraints**: *Maximum Length*: `64` |
| `postal_code` | `String` | Optional | Postal code<br><br>**Constraints**: *Maximum Length*: `16` |
| `country` | [`Iso3166CountryCode1`](../../doc/models/iso-3166-country-code-1.md) | Optional | Country code |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
address = Address.new(
  line1: 'line18',
  line2: 'line20',
  line3: 'line38',
  city: 'city6',
  region: 'region2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

