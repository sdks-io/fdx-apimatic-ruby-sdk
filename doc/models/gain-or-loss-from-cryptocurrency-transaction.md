
# Gain or Loss from Cryptocurrency Transaction

Tax information for a single cryptocurrency transaction. Replaced summer of 2025 by Tax1099Da for IRS form 1099-DA

*This model accepts additional fields of type Object.*

## Structure

`GainOrLossFromCryptocurrencyTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cryptocurrency_name` | `String` | Optional | Cryptocurrency name (e.g. Bitcoin) |
| `symbol` | `String` | Optional | Cryptocurrency abbreviation or symbol (e.g. BTC) |
| `quantity` | `Float` | Optional | Quantity (e.g. 0.0125662) |
| `sale_description` | `String` | Optional | Description of property (1099-B box 1a) |
| `date_acquired` | `Date` | Optional | Date acquired (1099-B box 1b) |
| `various_dates_acquired` | `TrueClass \| FalseClass` | Optional | Acquired on various dates (1099-B box 1b) |
| `date_of_sale` | `Date` | Optional | Date sold or disposed (1099-B box 1c) |
| `sales_price` | `Float` | Optional | Proceeds (not price per share, 1099-B box 1d) |
| `cost_basis` | `Float` | Optional | Cost or other basis (1099-B box 1e) |
| `long_or_short` | [`SaleTermType4`](../../doc/models/sale-term-type-4.md) | Optional | LONG or SHORT (1099-B box 2) |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
gain_or_loss_from_cryptocurrency_transaction = GainOrLossFromCryptocurrencyTransaction.new(
  cryptocurrency_name: 'cryptocurrencyName0',
  symbol: 'symbol6',
  quantity: 161.9,
  sale_description: 'saleDescription8',
  date_acquired: Date.iso8601('2021-07-15'),
  date_of_sale: Date.iso8601('2021-07-15'),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

