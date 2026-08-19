
# Code and Amount

Code and amount pair used on IRS W-2, K-1, etc.

*This model accepts additional fields of type Object.*

## Structure

`CodeAndAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | Code |
| `amount` | `Float` | Optional | Amount |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
code_and_amount = CodeAndAmount.new(
  code: 'code2',
  amount: 3.96,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

