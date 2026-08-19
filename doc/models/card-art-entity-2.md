
# Card Art Entity 2

Any art associated to the card related to the account

*This model accepts additional fields of type Object.*

## Structure

`CardArtEntity2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `label` | `String` | Optional | Display label for the specific image |
| `image_uri` | `String` | Optional | The [URI](https://datatracker.ietf.org/doc/html/rfc2397) link of a PNG, JPG or GIF image with proportions defined by [ISO 8710 ID-1](https://en.wikipedia.org/wiki/ISO/IEC_7810) with 340x210 ratio and width no greater than 512 pixels. The image at this URI must be accessible at all times, with no additional authentication headers. Typically this is an image resource located in the data provider's public web site or Content Delivery Network |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
card_art_entity2 = CardArtEntity2.new(
  label: 'label0',
  image_uri: 'imageUri8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

