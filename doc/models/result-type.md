
# Result Type

Flag to indicate if you want a lightweight array of metadata (AccountDescriptor or Tax or Operations) or full item details (Account or a Tax subclass or Availability details). If set to 'lightweight', should only return the fields associated with the metadata entity.

*This model accepts additional fields of type Object.*

## Enumeration

`ResultType`

## Fields

| Name |
|  --- |
| `DETAILS` |
| `LIGHTWEIGHT` |

## Example

```ruby
result_type = ResultType::DETAILS
```

