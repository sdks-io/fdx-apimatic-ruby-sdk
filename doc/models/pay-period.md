
# Pay Period

The date range and payment date for this paystub

*This model accepts additional fields of type Object.*

## Structure

`PayPeriod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pay_date` | `Date` | Required | The date of the payment for this paystub |
| `start_date` | `Date` | Optional | The start date of the pay period for this paystub |
| `end_date` | `Date` | Required | The end date of the pay period for this paystub |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
pay_period = PayPeriod.new(
  pay_date: Date.iso8601('2021-07-15'),
  end_date: Date.iso8601('2021-07-15'),
  start_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

