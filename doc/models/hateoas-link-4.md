
# Hateoas Link 4

General HATEOAS link for this API, specifying supported action (GET, POST, etc) and contentTypes (application/json, image/png, etc), but without any path parameter values

*This model accepts additional fields of type Object.*

## Structure

`HateoasLink4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Required | URL to invoke the action on the resource |
| `action` | [`HttpActionType2`](../../doc/models/http-action-type-2.md) | Optional | HTTP Method to use for the request |
| `rel` | `String` | Optional | Relation of this link to its containing entity, as defined by IETF RFC5988 with many relation values specified in its [Section 6.2.2](https://datatracker.ietf.org/doc/html/rfc5988#section-6.2.2), for example:<br><br>* `self` - Link to the current resource latest state or with more detail<br>* `prev` - Previous page in a paginated result set<br>* `next` - Subsequent page in a paginated result set<br>* `first` - First page in a paginated result set<br>* `last` - Last page in a paginated result set<br>* `related` - Link to a related resource, like a Transaction's referenceTransactionId<br>* `up` - Link to a related 'parent' resource, like a child account's parent account<br>* `payment` - Link to a payment-scheduling endpoint<br>  Specific to FDX, `rel` values can contain a data cluster or space-delimited list of data clusters which link to the referenced data type(s), for example:<br>* `ACCOUNT_DETAILED` - Link to the account's details via `/accounts/{accountId}`<br>* `PAYMENT_SUPPORT` - Link to the account's ID and bank ID for payments or transfers via `/accounts/{accountId}/payment-networks`<br>* `CUSTOMER_CONTACT` - Link to the account's customer contact details via `/accounts/{accountId}/contact`<br>* `TRANSACTIONS` - Link to the account's transactions list via `/accounts/{accountId}/transactions`<br>* `REWARDS` - Link to the account's reward program via `/reward-programs/{rewardProgramId}`<br>* `TRANSACTIONS REWARDS` - Specific link to the account's transaction rewards via `/accounts/{accountId}/reward-transactions`<br>* `STATEMENTS` - Link to the account's statements list via `/accounts/{accountId}/statements`<br>* `IMAGES` - Link to the transaction's images list via `/accounts/{accountId}/transaction-images/{imageId}` |
| `types` | [`Array[ContentTypes]`](../../doc/models/content-types.md) | Optional | Content-types that can be used in the Accept header |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
hateoas_link4 = HateoasLink4.new(
  href: 'https://api.fi.com/fdx/v4/accounts/12345',
  action: HttpActionType2::GET,
  rel: 'rel2',
  types: [
    ContentTypes::ENUM_IMAGETIFF,
    ContentTypes::ENUM_APPLICATIONJSON,
    ContentTypes::ENUM_APPLICATIONJWT
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

