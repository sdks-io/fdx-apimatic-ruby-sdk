
# Consent Resource Entity

Details of requested or granted resource and data clusters

*This model accepts additional fields of type Object.*

## Structure

`ConsentResourceEntity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `resource_type` | [`ConsentResourceType2`](../../doc/models/consent-resource-type-2.md) | Required | Type of resource for this permission |
| `resource_id` | `String` | Required | Identifier of resource being permissioned<br><br>**Constraints**: *Maximum Length*: `256` |
| `data_clusters` | [`Array[DataCluster]`](../../doc/models/data-cluster.md) | Required | Names of clusters for the permissioned resource<br><br>**Constraints**: *Minimum Items*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
consent_resource_entity = ConsentResourceEntity.new(
  resource_type: ConsentResourceType2::ACCOUNT,
  resource_id: 'resourceId6',
  data_clusters: [
    DataCluster::CUSTOMER_CONTACT,
    DataCluster::BILLS,
    DataCluster::BALANCES
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

