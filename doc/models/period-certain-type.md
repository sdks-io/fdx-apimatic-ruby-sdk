
# Period Certain Type

The number of modal periods comprising the duration of the certain period of an annuity payout.

| Value | Description |
|-----|-----|
| 5_YEAR | Five year duration |
| 10_YEAR | Ten year duration |
| 20_YEAR | Twenty year duration |
| 30_YEAR | Thirty year duration |
| NONE | Not a Period Certain |

*This model accepts additional fields of type Object.*

## Enumeration

`PeriodCertainType`

## Fields

| Name |
|  --- |
| `ENUM_5_YEAR` |
| `ENUM_10_YEAR` |
| `ENUM_20_YEAR` |
| `ENUM_30_YEAR` |
| `NONE` |

## Example

```ruby
period_certain_type = PeriodCertainType::ENUM_20_YEAR
```

