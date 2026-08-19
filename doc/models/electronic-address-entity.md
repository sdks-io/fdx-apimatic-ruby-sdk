
# Electronic Address Entity

Electronic address details

*This model accepts additional fields of type Object.*

## Structure

`ElectronicAddressEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `email_address_text` | `String` | Optional | Value of the email address |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
electronic_address_entity = ElectronicAddressEntity.new(
  email_address_text: 'emailAddressText8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

