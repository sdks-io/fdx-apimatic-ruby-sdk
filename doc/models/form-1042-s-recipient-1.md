
# Form 1042 S Recipient 1

Boxes 13a, 13c-n, 13p, Recipient for Form 1042-S

*This model accepts additional fields of type Object.*

## Structure

`Form1042SRecipient1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tin` | `String` | Optional | Issuer or recipient Tax Identification Number. The issuer TIN should normally not be truncated or masked. The recipient TIN may be truncated or masked on this recipient copy (though the full TIN will be filed on IRS copy). Usually EIN for issuer and SSN for recipient |
| `party_type` | [`TaxPartyType2`](../../doc/models/tax-party-type-2.md) | Optional | Type of issuer or recipient legal entity, as "BUSINESS" or "INDIVIDUAL". Commonly BUSINESS for issuer and INDIVIDUAL for recipient |
| `individual_name` | [`IndividualName4`](../../doc/models/individual-name-4.md) | Optional | Individual issuer or recipient name |
| `business_name` | [`BusinessName4`](../../doc/models/business-name-4.md) | Optional | Business issuer or recipient name |
| `address` | [`TaxFormAddress5`](../../doc/models/tax-form-address-5.md) | Optional | Issuer or recipient address |
| `phone` | [`TelephoneNumberPlusExtension1`](../../doc/models/telephone-number-plus-extension-1.md) | Optional | Issuer or recipient telephone number |
| `email` | `String` | Optional | Issuer or recipient email address. (Additional information, not part of IRS forms) |
| `ch_3_status_code` | `String` | Optional | Ch. 3 status code,<br><br>* Box 12b, Withholding Agent,<br>* Box 13j, Recipient,<br>* Box 15b, Intermediary or flow-through entity,<br>* Box 16d, Payer |
| `ch_4_status_code` | `String` | Optional | Ch. 4 status code,<br><br>* Box 12c, Withholding Agent,<br>* Box 13k, Recipient,<br>* Box 15c, Intermediary or flow-through entity,<br>* Box 16e, Payer |
| `giin` | `String` | Optional | Agent's Global Intermediary Identification Number (GIIN),<br><br>* Box 12e, Withholding Agent,<br>* Box 13l, Recipient,<br>* Box 15e, Intermediary or flow-through entity,<br>* Box 16c, Payer |
| `foreign_tin` | `String` | Optional | Foreign tax identification number, if any,<br><br>* Box 12g, Withholding Agent,<br>* Box 13m, Recipient,<br>* Box 15g, Intermediary or flow-through entity |
| `lob_code` | `String` | Optional | Box 13n, Recipient's LOB code, if any |
| `date_of_birth` | `Date` | Optional | Box 13p, Recipient's date of birth |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
form_1042_s_recipient1 = Form1042SRecipient1.new(
  tin: 'tin0',
  party_type: TaxPartyType2::BUSINESS,
  individual_name: IndividualName4.new(
    first: 'first0',
    middle: 'middle0',
    last: 'last4',
    suffix: 'suffix4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  business_name: BusinessName4.new(
    name1: 'name18',
    name2: 'name22',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  address: TaxFormAddress5.new(
    line1: 'line18',
    line2: 'line20',
    line3: 'line38',
    city: 'city6',
    region: 'region2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  date_of_birth: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

