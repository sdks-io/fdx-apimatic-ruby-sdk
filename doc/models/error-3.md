
# Error 3

Present if an error was encountered while retrieving this account

*This model accepts additional fields of type Object.*

## Structure

`Error3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | Error code defined by FDX API Specification or Data Provider indicating the error situation which has occurred |
| `message` | `String` | Optional | End user displayable information which might help the customer diagnose an error |
| `debug_message` | `String` | Optional | Message used to debug the root cause of the error. Contents should not be used in consumer's business logic. Can change at any time and should only be used for consumer to communicate with the data provider about an issue. Provider can include an error GUID in message for their use. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error3 = Error3.new(
  code: 'code0',
  message: 'message8',
  debug_message: 'debugMessage8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

