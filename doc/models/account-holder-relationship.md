
# Account Holder Relationship

Types of relationships between accounts and holders. Some definitions:

- AUTHORIZED_SIGNER - An Authorized Signer is an individual who has been given permission
  by the account owner/holder to sign checks, make withdrawals, and conduct transactions
  on behalf of an account holder for deposit account types, such as checking or savings,
  but does not own the account. They may also have an ability to make changes to the account
  (e.g. can close the account). Role is the same for Canadian chequing accounts
- AUTHORIZED_USER - An Authorized User is an individual added to a credit card account by
  the primary account holder, who has been authorized to make purchases using the card,
  but has no legal responsibility to repay the debt. The primary account holder remains
  legally responsible for repaying the debt for all charges incurred, including those of
  the Authorized User. Authorized User may not have access to the full account control
  (e.g. cannot close the account)

*This model accepts additional fields of type Object.*

## Enumeration

`AccountHolderRelationship`

## Fields

| Name |
|  --- |
| `AUTHORIZED_SIGNER` |
| `AUTHORIZED_USER` |
| `BUSINESS` |
| `EXECUTOR` |
| `FOR_BENEFIT_OF` |
| `FOR_BENEFIT_OF_PRIMARY` |
| `FOR_BENEFIT_OF_PRIMARY_JOINT_RESTRICTED` |
| `FOR_BENEFIT_OF_SECONDARY` |
| `FOR_BENEFIT_OF_SECONDARY_JOINT_RESTRICTED` |
| `FOR_BENEFIT_OF_SOLE_OWNER_RESTRICTED` |
| `JOINT` |
| `POWER_OF_ATTORNEY` |
| `PRIMARY` |
| `PRIMARY_BORROWER` |
| `PRIMARY_JOINT` |
| `PRIMARY_JOINT_TENANTS` |
| `SECONDARY` |
| `SECONDARY_BORROWER` |
| `SECONDARY_JOINT` |
| `SECONDARY_JOINT_TENANTS` |
| `SOLE_OWNER` |
| `TRUSTEE` |
| `UNIFORM_TRANSFER_TO_MINOR` |

## Example

```ruby
account_holder_relationship = AccountHolderRelationship::FOR_BENEFIT_OF_SECONDARY_JOINT_RESTRICTED
```

