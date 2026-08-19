
# Iso 93622022 Business Identifier Code Entity

[ISO 9362:2022](https://www.iso.org/standard/84108.html)
Business Identifier Code for Financial Institutions
(see [whitepaper](https://www.swift.com/swift-resource/14256/download)), supersedes ISO 9362:2014

*This model accepts additional fields of type Object.*

## Structure

`Iso93622022BusinessIdentifierCodeEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `business_id_code_2022` | `String` | Optional | ISO 9362:2022 business identifier code of the financial institution<br><br>**Constraints**: *Maximum Length*: `11` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
iso_9362_2022_business_identifier_code_entity = Iso93622022BusinessIdentifierCodeEntity.new(
  business_id_code2022: 'businessIdCode20228',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

