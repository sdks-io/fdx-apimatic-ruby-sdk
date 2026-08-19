
# Intermediary

Data Access Platform, Service Provider, or any other entity in the data sharing chain between a Data Provider to a Data Recipient. Properties in this structure use 'snake_case' names to match the properties in [IETF RFC 7591](https://datatracker.ietf.org/doc/rfc7591/)

*This model accepts additional fields of type Object.*

## Structure

`Intermediary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of intermediary party |
| `description` | `String` | Optional | A short description of the intermediary |
| `uri` | `String` | Optional | A URL string of a web page providing information about the intermediary |
| `logo_uri` | `String` | Optional | A URL string that references a logo for this intermediary |
| `contacts` | `Array[String]` | Optional | Array of strings representing ways to contact people responsible for this intermediary |
| `registry_references` | [`Array[RegistryReference]`](../../doc/models/registry-reference.md) | Optional | Registry references for this intermediary |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
intermediary = Intermediary.new(
  name: 'name4',
  description: 'description6',
  uri: 'uri8',
  logo_uri: 'logo_uri0',
  contacts: [
    'contacts1'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

