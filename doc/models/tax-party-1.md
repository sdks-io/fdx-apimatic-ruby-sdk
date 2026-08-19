
# Tax Party 1

Recipient's name, address, phone, and TIN. Recipient data need only be transmitted on enclosing TaxStatement, if it is the same on all its included tax forms.

*This model accepts additional fields of type Object.*

## Structure

`TaxParty1`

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
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tax_party1 = TaxParty1.new(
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
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

