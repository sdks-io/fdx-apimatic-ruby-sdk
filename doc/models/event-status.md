
# Event Status

Current status of indicated entity after reported event change. Not all statuses will be supported on all entity types by all data providers

*This model accepts additional fields of type Object.*

## Enumeration

`EventStatus`

## Fields

| Name |
|  --- |
| `ACTIVE` |
| `EXPIRED` |
| `REVOKED` |
| `SUSPENDED` |

## Example

```ruby
event_status = EventStatus::REVOKED
```

