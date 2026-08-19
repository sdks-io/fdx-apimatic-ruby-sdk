
# Option Security Entity

An option

*This model accepts additional fields of type Object.*

## Structure

`OptionSecurityEntity`

## Inherits From

[`SecurityEntity`](../../doc/models/security-entity.md)

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `secured` | [`Secured2`](../../doc/models/secured-2.md) | Optional | How the option is secured. One of NAKED, COVERED |
| `option_type` | [`OptionType2`](../../doc/models/option-type-2.md) | Optional | Option type. One of PUT, CALL |
| `strike_price` | `Float` | Optional | Strike price / Unit price |
| `expire_date` | `Date` | Optional | Expiration date of option |
| `shares_per_contract` | `Float` | Optional | Shares per contract |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
option_security_entity = OptionSecurityEntity.new(
  secured: Secured2::COVERED,
  option_type: OptionType2::CALL,
  strike_price: 21.32,
  expire_date: Date.iso8601('2021-07-15'),
  shares_per_contract: 238.12,
  security_category: 'Option Security entity',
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

