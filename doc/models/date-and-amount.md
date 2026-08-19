
# Date and Amount

Date, description, and amount. When used in 1098-Q, description is optional

*This model accepts additional fields of type Object.*

## Structure

`DateAndAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `date` | `Date` | Optional | Date of amount. When used in 1098-Q, date of last payment in month |
| `description` | `String` | Optional | Description of amount. When used in 1098-Q, may use MonthAbbreviation |
| `amount` | `Float` | Optional | Amount of payment or receipt. When used in 1098-Q, monthly total |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
date_and_amount = DateAndAmount.new(
  date: Date.iso8601('2021-07-15'),
  description: 'description2',
  amount: 18.44,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

