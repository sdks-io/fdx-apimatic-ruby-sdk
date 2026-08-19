
# Cardinality Filter Type 2

Optional selection constraint defining the number of accounts that may or must be selected by customer during authorization. If present, the Data Provider SHOULD restrict account selection to number of accounts matching the provided value. Possible values `SINGLE`, `MULTIPLE`, or `ALL`. See corresponding parameter at `./fdxapi.components.yaml#/components/parameters/CardinalityQuery`

*This model accepts additional fields of type Object.*

## Enumeration

`CardinalityFilterType2`

## Fields

| Name |
|  --- |
| `ALL` |
| `MULTIPLE` |
| `SINGLE` |

## Example

```ruby
cardinality_filter_type2 = CardinalityFilterType2::MULTIPLE
```

