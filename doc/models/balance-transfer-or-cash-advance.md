
# Balance Transfer or Cash Advance

A single balance transfer or cash advance category on the account and its associated annual percentage rate (APR) and fee

*This model accepts additional fields of type Object.*

## Structure

`BalanceTransferOrCashAdvance`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`BalanceTransferAndCashAdvanceType2`](../../doc/models/balance-transfer-and-cash-advance-type-2.md) | Optional | The type of transfer or advance, `BALANCE_TRANSFER`, `CASH_ADVANCE`, `DIRECT_DEPOSIT_CASH_ADVANCE`, `CHECK_CASH_ADVANCE`, `OTC_CASH_ADVANCE` |
| `apr` | `Float` | Optional | The annual percentage rate (APR) charged for this type of transfer or advance |
| `fee` | `Float` | Optional | The minimum fee charged for this type of transfer or advance. The value is zero if not charged on this type<br><br>**Default**: `0` |
| `fee_percentage` | `Float` | Optional | The fee charged as a percentage of the transfer or advance. If percentage result is smaller than `fee`, the `fee` amount is charged |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
balance_transfer_or_cash_advance = BalanceTransferOrCashAdvance.new(
  type: BalanceTransferAndCashAdvanceType2::OTC_CASH_ADVANCE,
  apr: 160.24,
  fee: 0,
  fee_percentage: 242.38,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

