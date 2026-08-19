
# Investment Loan Entity

Any loan information against an investment account

*This model accepts additional fields of type Object.*

## Structure

`InvestmentLoanEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `loan_id` | `String` | Optional | Unique identifier for this loan |
| `loan_description` | `String` | Optional | Description of loan |
| `initial_loan_balance` | `Float` | Optional | Initial loan balance amount |
| `loan_start_date` | `Date` | Optional | Start date of the loan |
| `current_loan_balance` | `Float` | Optional | Current loan principal balance amount |
| `date_as_of` | `DateTime` | Optional | Date and time of current loan balance |
| `loan_rate` | `Float` | Optional | Loan annual interest rate for the loan |
| `loan_payment_amount` | `Float` | Optional | Loan payment amount |
| `loan_payment_frequency` | [`EventFrequency2`](../../doc/models/event-frequency-2.md) | Optional | Defines how often the loan payment repeats |
| `loan_payment_initial` | `Float` | Optional | Initial number of loan payments |
| `loan_payments_remaining` | `Integer` | Optional | Remaining number of loan payments |
| `loan_maturity_date` | `Date` | Optional | Expected loan end date |
| `loan_interest_to_date` | `Float` | Optional | Total interest paid to date on this loan |
| `loan_total_projected_interest` | `Float` | Optional | Total projected interest to be paid on this loan |
| `loan_next_payment_date` | `Date` | Optional | The next payment date for the loan |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
investment_loan_entity = InvestmentLoanEntity.new(
  loan_id: 'loanId0',
  loan_description: 'loanDescription6',
  initial_loan_balance: 84.7,
  loan_start_date: Date.iso8601('2021-07-15'),
  current_loan_balance: 86.44,
  date_as_of: DateTimeHelper.from_rfc3339('2021-07-15T14:46:41.375Z'),
  loan_maturity_date: Date.iso8601('2021-07-15'),
  loan_next_payment_date: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

