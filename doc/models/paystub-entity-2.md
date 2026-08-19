
# Paystub Entity 2

JSON response containing Base64-encoded PaystubPdf content if not encrypted, or as the JSON payload which is encrypted for an application/jwt response

*This model accepts additional fields of type Object.*

## Structure

`PaystubEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paystub_id` | `String` | Optional | The paystub identification number requested. This can be any ID which the data provider creates specific to the consenting person's paystub, perhaps simply the pay date as a string optionally followed by a sequence number: "2024-09-30-01". Need only be unique within the current employee's consent / token, according to data provider's preference<br><br>**Constraints**: *Maximum Length*: `256` |
| `paystub_pdf` | `Binary` | Optional | The Base64-encoded content of the paystub PDF file |
| `embedded_data` | `TrueClass \| FalseClass` | Optional | Whether the paystub PDF also contains an embedded JSON payload of the Paystub data. That should include three custom properties: `fdxVersion` containing the version number of the FDX release, `fdxSoftwareId` if software creating the embedded data is registered with FDX, and `fdxJson` containing the JSON payload matching the Paystub entity defined here |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
paystub_entity2 = PaystubEntity2.new(
  paystub_id: 'paystubId0',
  paystub_pdf: nil,
  embedded_data: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

