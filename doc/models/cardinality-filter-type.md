
# Cardinality Filter Type

Optional selection constraint defining the number of accounts that may or must be selected by customer during authorization. If present in `/authorize` API request,

* `SINGLE` - Authorization server SHOULD enforce single-selection UI
* `ALL` - Authorization server SHOULD require customer to select all accounts. (For credit decisioning use case)
* `MULTIPLE` - Same as omitting, customer can select any number of accounts

*This model accepts additional fields of type Object.*

## Enumeration

`CardinalityFilterType`

## Fields

| Name |
|  --- |
| `ALL` |
| `MULTIPLE` |
| `SINGLE` |

## Example

```ruby
cardinality_filter_type = CardinalityFilterType::SINGLE
```

