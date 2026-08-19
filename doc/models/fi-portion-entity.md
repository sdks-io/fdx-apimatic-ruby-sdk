
# Fi Portion Entity

Financial Institution-specific asset allocation

*This model accepts additional fields of type Object.*

## Structure

`FiPortionEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `asset_class` | `String` | Optional | Financial Institution-specific asset class |
| `percent` | `Float` | Optional | Percentage of asset class that falls under this asset |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
fi_portion_entity = FiPortionEntity.new(
  asset_class: 'assetClass2',
  percent: 197.44,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

