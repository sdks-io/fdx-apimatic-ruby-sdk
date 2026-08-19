
# Business Customer Entity 2

The business customer information, only used if 'type' is 'BUSINESS'.

*This model accepts additional fields of type Object.*

## Structure

`BusinessCustomerEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of business customer |
| `registered_agents` | [`Array[CustomerNameEntity]`](../../doc/models/customer-name-entity.md) | Optional | A list of registered agents who act on behalf of the business customer |
| `registered_id` | `String` | Optional | The registered tax identification number (TIN) or other identifier of business customer |
| `industry_code` | [`IndustryCode`](../../doc/models/industry-code.md) | Optional | Industry code and type |
| `domicile` | [`DomicileEntity1`](../../doc/models/domicile-entity-1.md) | Optional | The country and region of the business customer's location |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
business_customer_entity2 = BusinessCustomerEntity2.new(
  name: 'name6',
  registered_agents: [
    CustomerNameEntity.new(
      first: 'first6',
      middle: 'middle6',
      last: 'last0',
      suffix: 'suffix0',
      prefix: 'prefix8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    CustomerNameEntity.new(
      first: 'first6',
      middle: 'middle6',
      last: 'last0',
      suffix: 'suffix0',
      prefix: 'prefix8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    CustomerNameEntity.new(
      first: 'first6',
      middle: 'middle6',
      last: 'last0',
      suffix: 'suffix0',
      prefix: 'prefix8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  registered_id: 'registeredId0',
  industry_code: IndustryCode.new(
    type: IndustryClassificationSystem2::SIC,
    code: 'code0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  domicile: DomicileEntity1.new(
    region: 'region2',
    country: Iso3166CountryCode7::EC,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

