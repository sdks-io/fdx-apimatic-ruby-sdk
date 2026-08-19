
# Data Cluster

Name of permissioned Data Cluster. For Data Cluster definitions refer to the Consent Components > Data Clusters section of the User Experience Guidelines document included in the FDX API. `ACCOUNT_PAYMENTS` is deprecated and replaced with `PAYMENT_SUPPORT` in FDX release V6.1.0, `ACCOUNT_PAYMENTS` will be removed with V7 release

*This model accepts additional fields of type Object.*

## Enumeration

`DataCluster`

## Fields

| Name |
|  --- |
| `ACCOUNT_BASIC` |
| `ACCOUNT_DETAILED` |
| `ACCOUNT_PAYMENTS` |
| `BALANCES` |
| `BILLS` |
| `CUSTOMER_CONTACT` |
| `CUSTOMER_PERSONAL` |
| `IMAGES` |
| `INVESTMENTS` |
| `NOTIFICATIONS` |
| `PAYMENT_SUPPORT` |
| `REWARDS` |
| `SCHEDULED_PAYMENTS` |
| `SOCIAL_SECURITY_NUMBER` |
| `STATEMENTS` |
| `TAX` |
| `TERMS_AND_CONDITIONS` |
| `TRANSACTIONS` |
| `TRANSFERS` |

## Example

```ruby
data_cluster = DataCluster::ACCOUNT_DETAILED
```

