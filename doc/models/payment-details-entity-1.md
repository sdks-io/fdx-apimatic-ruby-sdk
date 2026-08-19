
# Payment Details Entity 1

Breakdown of payment details

*This model accepts additional fields of type Object.*

## Structure

`PaymentDetailsEntity1`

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
payment_details_entity1 = PaymentDetailsEntity1.new(
  principal_amount: 75.6,
  interest_amount: 255.28,
  insurance_amount: 128.84,
  escrow_amount: 105.86,
  pmi_amount: 27.42,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

