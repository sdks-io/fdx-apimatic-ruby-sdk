
# Payment Details Entity

Details of this payment

*This model accepts additional fields of type Object.*

## Structure

`PaymentDetailsEntity`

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
payment_details_entity = PaymentDetailsEntity.new(
  principal_amount: 17.7,
  interest_amount: 197.38,
  insurance_amount: 186.74,
  escrow_amount: 47.96,
  pmi_amount: 85.32,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

