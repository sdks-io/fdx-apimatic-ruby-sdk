
# Payee Entity Error Exception

Payee to whom funds can be transferred. Can be extended to support additional types of payees

*This model accepts additional fields of type Object.*

## Structure

`PayeeEntityErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant` | [`MerchantEntity1`](../../doc/models/merchant-entity-1.md) | Required | When payee is a merchant, typically a business from which goods or services are rendered, this field will be populated |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PayeeEntityErrorException => e
  puts "Caught PayeeEntityErrorException: #{e.message}"
end
```

