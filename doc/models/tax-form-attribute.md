
# Tax Form Attribute

An additional tax form attribute for use when a defined field is not available

*This model accepts additional fields of type Object.*

## Structure

`TaxFormAttribute`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of attribute |
| `value` | `String` | Optional | Value of attribute |
| `box_number` | `String` | Optional | Box number on a tax form, if any |
| `code` | `String` | Optional | Tax form code for the given box number, if any |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tax_form_attribute = TaxFormAttribute.new(
  name: 'name2',
  value: 'value4',
  box_number: 'boxNumber0',
  code: 'code0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

