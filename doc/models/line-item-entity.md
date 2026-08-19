
# Line Item Entity

A line item within a transaction

*This model accepts additional fields of type Object.*

## Structure

`LineItemEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `String` | Optional | The description of the line item |
| `amount` | `Float` | Optional | The amount of money attributable to this line item |
| `check_number` | `Integer` | Optional | Check number |
| `memo` | `String` | Optional | Secondary item description<br><br>**Constraints**: *Maximum Length*: `255` |
| `reference` | `String` | Optional | A reference number |
| `image_ids` | `Array[String]` | Optional | Array of image identifiers (unique to transaction) used to retrieve images of check or transaction receipt |
| `links` | [`Array[HateoasLink]`](../../doc/models/hateoas-link.md) | Optional | Links (unique to this Transaction) used to retrieve images of checks or transaction receipts, or invoke other APIs |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
line_item_entity = LineItemEntity.new(
  description: 'description8',
  amount: 36.8,
  check_number: 180,
  memo: 'memo2',
  reference: 'reference4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

