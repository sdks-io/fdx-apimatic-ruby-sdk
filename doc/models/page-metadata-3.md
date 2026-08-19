
# Page Metadata 3

Information required to paginate results

*This model accepts additional fields of type Object.*

## Structure

`PageMetadata3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `next_offset` | `String` | Optional | Opaque identifier. Does not need to be numeric or have any specific pattern. Deprecated in favor of nextPageKey, will be removed with a future major release |
| `next_page_key` | `String` | Optional | Opaque identifier. Does not need to be numeric or have any specific pattern. Implementation specific |
| `prev_offset` | `String` | Optional | Opaque identifier. Does not need to be numeric or have any specific pattern. Deprecated in favor of previousPageKey, will be removed with a future major release |
| `previous_page_key` | `String` | Optional | Opaque identifier. Does not need to be numeric or have any specific pattern. Implementation specific |
| `total_elements` | `Integer` | Optional | Total number of elements |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
page_metadata3 = PageMetadata3.new(
  next_offset: '2',
  next_page_key: '2',
  prev_offset: '1',
  previous_page_key: '1',
  total_elements: 3,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

