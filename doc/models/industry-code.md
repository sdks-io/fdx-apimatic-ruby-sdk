
# Industry Code

Industry code and type

*This model accepts additional fields of type Object.*

## Structure

`IndustryCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`IndustryClassificationSystem2`](../../doc/models/industry-classification-system-2.md) | Optional | Code type |
| `code` | `String` | Optional | Code value |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
industry_code = IndustryCode.new(
  type: IndustryClassificationSystem2::MOODYS,
  code: 'code8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

