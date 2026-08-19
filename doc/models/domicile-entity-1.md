
# Domicile Entity 1

The country and region of the business customer's location

*This model accepts additional fields of type Object.*

## Structure

`DomicileEntity1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `region` | `String` | Optional | Country sub-division; state or province or territory. For U.S. addresses can be a 2-character code from `StateCode`. For Canadian addresses can be a 2-character code from `ProvinceTerritoryCode`<br><br>**Constraints**: *Maximum Length*: `64` |
| `country` | [`Iso3166CountryCode7`](../../doc/models/iso-3166-country-code-7.md) | Optional | ISO 3166 Country Code |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
domicile_entity1 = DomicileEntity1.new(
  region: 'region6',
  country: Iso3166CountryCode7::TM,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

