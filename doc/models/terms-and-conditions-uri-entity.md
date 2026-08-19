
# Terms and Conditions Uri Entity

A static public-facing URI which returns account terms and conditions via PDF files or web content rather than the JSON data elements defined in parallel

*This model accepts additional fields of type Object.*

## Structure

`TermsAndConditionsUriEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uri` | `String` | Optional | Static public-facing URI which can return terms and conditions PDF files or HTML content |
| `title` | `String` | Optional | Name or description of the content that will be returned from the uri |
| `type` | [`UriContentType2`](../../doc/models/uri-content-type-2.md) | Optional | What type of document or content lives at the uri, one of PDF or HTML |
| `lang` | `String` | Optional | The ISO 639-1 two-character language code of the content if it is not in English, as listed at [ISO 639.2](https://www.loc.gov/standards/iso639-2/php/code_list.php). Requestor indicates desired non-English language(s) in Accept-Language request header<br><br>**Default**: `'en'` |
| `effective_date` | `Date` | Optional | Date that the document or content became effective |
| `expire_date` | `Date` | Optional | Date that the document or content will expire |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
terms_and_conditions_uri_entity = TermsAndConditionsUriEntity.new(
  uri: 'uri2',
  title: 'title4',
  type: UriContentType2::HTML,
  lang: 'en',
  effective_date: Date.iso8601('2021-07-15'),
  expire_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

