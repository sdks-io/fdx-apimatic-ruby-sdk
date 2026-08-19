
# Data Provider at Ecosystem Registry

Record of Data Provider at Ecosystem Registry. Properties in this structure use 'snake_case' names to match the properties in [IETF RFC 7591](https://datatracker.ietf.org/doc/rfc7591/).

*This model accepts additional fields of type Object.*

## Structure

`DataProviderAtEcosystemRegistry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of intermediary party |
| `description` | `String` | Optional | A short description of the intermediary |
| `uri` | `String` | Optional | A URL string of a web page providing information about the intermediary |
| `logo_uri` | `String` | Optional | A URL string that references a logo for this intermediary |
| `contacts` | `Array[String]` | Optional | Array of strings representing ways to contact people responsible for this intermediary |
| `registry_references` | [`Array[RegistryReference]`](../../doc/models/registry-reference.md) | Optional | Registry references for this intermediary |
| `data_provider_id` | `String` | Optional | Data Provider Id at ecosystem registry<br><br>**Constraints**: *Maximum Length*: `256` |
| `scope` | `String` | Optional | Space-separated array of provider-supported data clusters |
| `duration_type` | [`Array[ConsentDurationType]`](../../doc/models/consent-duration-type.md) | Optional | The allowable duration types of consent for Data Recipient consumers |
| `duration_period` | `Integer` | Optional | The maximum consent duration in days for duration_type TIME_BOUND for the Data Recipient |
| `lookback_period` | `Integer` | Optional | The maximum number of days allowed for Data Recipients to obtain in transaction history |
| `intermediaries` | [`Array[Intermediary]`](../../doc/models/intermediary.md) | Optional | An array of the intermediaries for this data provider |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
data_provider_at_ecosystem_registry = DataProviderAtEcosystemRegistry.new(
  name: 'name2',
  description: 'description2',
  uri: 'uri6',
  logo_uri: 'logo_uri8',
  contacts: [
    'contacts9'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

