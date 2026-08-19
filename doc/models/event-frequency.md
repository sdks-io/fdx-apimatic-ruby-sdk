
# Event Frequency

Defines how often an event occurs in a series such as a sequence of payments. Actual payment processing or other event date may be moved by processor to precede or succeed the specified date so it doesn't land on a weekend or holiday

* `ONETIME`: A single, one-time payment or event on scheduled date
* `DAILY`: A payment or event every single day
* `WEEKLY`: Payment or event every 7 days
* `BIWEEKLY`: Payment or event every 14 days
* `SEMIMONTHLY`: Payment or event every 15 days, same as `TWICEMONTHLY`, deprecated and will be removed in next major release
* `TWICEMONTHLY`: Payment or event every 15 days, often on 15th and last day of month, same as `SEMIMONTHLY`
* `FOURWEEKS`: Payment or event every 28 days
* `DUEDATE`: Payment on the actual obligation due date when scheduled with Payee, often monthly, on correct date even if it moves around to avoid weekends or holidays
* `MONTHLY`: Payment or event monthly on the same date each month
* `BIMONTHLY`: Payment or event every other month on the same day of the month
* `QUARTERLY`: Payment or event every third month on the same day of the month
* `SEMIANNUALLY`: Payment or event every six months on the same day of the month
* `ANNUALLY`: Payment or event every year on the same date
* `OTHER`: Payment or event on another frequency schedule not included in this list

*This model accepts additional fields of type Object.*

## Enumeration

`EventFrequency`

## Fields

| Name |
|  --- |
| `ONETIME` |
| `DAILY` |
| `WEEKLY` |
| `BIWEEKLY` |
| `SEMIMONTHLY` |
| `TWICEMONTHLY` |
| `FOURWEEKS` |
| `DUEDATE` |
| `MONTHLY` |
| `BIMONTHLY` |
| `QUARTERLY` |
| `SEMIANNUALLY` |
| `ANNUALLY` |
| `OTHER` |

## Example

```ruby
event_frequency = EventFrequency::FOURWEEKS
```

