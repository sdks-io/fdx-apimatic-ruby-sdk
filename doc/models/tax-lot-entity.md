
# Tax Lot Entity

Block of securities receiving the same tax treatment

*This model accepts additional fields of type Object.*

## Structure

`TaxLotEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `original_purchase_date` | `Date` | Optional | Lot acquired date |
| `quantity` | `Float` | Optional | Lot quantity |
| `purchased_price` | `Float` | Optional | Original purchase price |
| `cost_basis` | `Float` | Optional | Total amount of money spent acquiring this lot including any fees or commission expenses incurred |
| `current_value` | `Float` | Optional | Lot market value |
| `position_type` | [`PositionType1`](../../doc/models/position-type-1.md) | Optional | LONG, SHORT |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tax_lot_entity = TaxLotEntity.new(
  original_purchase_date: Date.iso8601('2021-07-15'),
  quantity: 8,
  purchased_price: 26.08,
  cost_basis: 185.14,
  current_value: 253.1,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

