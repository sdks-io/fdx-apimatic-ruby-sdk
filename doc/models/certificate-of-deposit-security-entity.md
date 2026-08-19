
# Certificate of Deposit Security Entity

A Certificate of Deposit held on an investment account

*This model accepts additional fields of type Object.*

## Structure

`CertificateOfDepositSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `term` | `Integer` | Optional | Term of CD in months |
| `maturity_date` | `Date` | Optional | Certificate of Deposit maturity date |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
certificate_of_deposit_security_entity = CertificateOfDepositSecurityEntity.new(
  term: 4,
  maturity_date: Date.iso8601('2021-07-15'),
  security_category: 'Certificate Of Deposit Security entity',
  fi_attributes: [
    FiAttributeEntity.new(
      name: 'name6',
      value: 'value8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    FiAttributeEntity.new(
      name: 'name6',
      value: 'value8',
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

