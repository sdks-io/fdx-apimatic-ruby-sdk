
# Tax Statement List

Tax statement list containing one or more tax statements

*This model accepts additional fields of type Object.*

## Structure

`TaxStatementList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statements` | [`Array[TaxStatement]`](../../doc/models/tax-statement.md) | Optional | The list of tax statements |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tax_statement_list = TaxStatementList.new(
  statements: [
    TaxStatement.new(
      tax_year: 2018,
      corrected: false,
      account_id: 'accountId8',
      tax_form_id: 'taxFormId4',
      tax_form_date: Date.iso8601('2016-03-13'),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

