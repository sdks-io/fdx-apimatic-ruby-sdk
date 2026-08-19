
# Bill Entity

A statement of a payment due on an account

*This model accepts additional fields of type Object.*

## Structure

`BillEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `total_payment_due` | `Float` | Optional | Total payment due or next payment due as it appears on the account statement. Monthly payment due for loans. May be the same amount as the `statementBalance` |
| `minimum_payment_due` | `Float` | Optional | The minimum amount which is due on the account statement |
| `due_date` | `Date` | Optional | The date that the payment is due as indicated on the statement |
| `auto_pay_enabled` | `TrueClass \| FalseClass` | Optional | Whether the user's bill is paid automatically as indicated on the statement |
| `auto_pay_amount` | `Float` | Optional | The amount of money the user has set to autopay this bill as indicated on the statement |
| `auto_pay_date` | `Date` | Optional | The date the autopayment is set to trigger for this bill as indicated on the statement |
| `past_due_amount` | `Float` | Optional | The amount that the user should have already paid as it appears on the statement. The value is negative if the user owes money |
| `last_payment_amount` | `Float` | Optional | The amount of the most recent payment as indicated on the statement |
| `last_payment_date` | `Date` | Optional | The date of most recent payment as indicated on the statement |
| `statement_balance` | `Float` | Optional | The amount of the last statement. The value is negative if the user owes money |
| `statement_date` | `Date` | Optional | The date the statement was issued |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bill_entity = BillEntity.new(
  total_payment_due: 4.12,
  minimum_payment_due: 28.56,
  due_date: Date.iso8601('2021-07-15'),
  auto_pay_enabled: false,
  auto_pay_amount: 38.6,
  auto_pay_date: Date.iso8601('2021-07-15'),
  last_payment_date: Date.iso8601('2021-07-15'),
  statement_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

