
# Payment Details Entity 4

Payment details

*This model accepts additional fields of type Object.*

## Structure

`PaymentDetailsEntity4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `principal_amount` | `Float` | Optional | The amount of payment applied to principal |
| `interest_amount` | `Float` | Optional | The amount of payment applied to interest |
| `insurance_amount` | `Float` | Optional | The amount of payment applied to life/health/accident insurance on the loan |
| `escrow_amount` | `Float` | Optional | The amount of payment applied to escrow |
| `pmi_amount` | `Float` | Optional | The amount of payment applied to PMI |
| `fees_amount` | `Float` | Optional | The amount of payment applied to fees |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_details_entity4 = PaymentDetailsEntity4.new(
  principal_amount: 94.9,
  interest_amount: 84.78,
  insurance_amount: 43.34,
  escrow_amount: 64.64,
  pmi_amount: 197.92,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

