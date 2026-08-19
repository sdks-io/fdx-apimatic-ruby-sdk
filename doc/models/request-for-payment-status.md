
# Request for Payment Status

Defines the Request For Payment lifecycle.

* `ACCEPTED`: The RFP was authorized and payment transaction is complete or processing
* `BLOCKED`: The RFP was authorized but payment requested was blocked
* `CANCELLED`: The RFP was authorized but payment requested was cancelled
* `EXPIRED`: The Request for Payment has expired before action
* `PARTIALLY_ACCEPTED`: The RFP was authorized and payment requested is partially accepted / processing
* `PENDING`: The RFP was authorized and payment requested is now pending
* `PRESENTED`: Request for Payment has been presented to the Debtor and awaits authorization
* `RECEIVED`: The RFP was authorized and payment instruction has been received by Debtor
* `REJECTED`: The RFP was authorized but payment transaction has been rejected

*This model accepts additional fields of type Object.*

## Enumeration

`RequestForPaymentStatus`

## Fields

| Name |
|  --- |
| `ACCEPTED` |
| `BLOCKED` |
| `CANCELLED` |
| `EXPIRED` |
| `PARTIALLY_ACCEPTED` |
| `PENDING` |
| `PRESENTED` |
| `RECEIVED` |
| `REJECTED` |

## Example

```ruby
request_for_payment_status = RequestForPaymentStatus::PENDING
```

