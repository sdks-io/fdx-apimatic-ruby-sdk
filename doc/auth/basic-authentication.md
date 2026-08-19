
# Basic Authentication



Documentation for accessing and setting credentials for TaxBasicAuth.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| Username | `String` | The username to use with basic authentication | `username` |
| Password | `String` | The password to use with basic authentication | `password` |



**Note:** Auth credentials can be set using `TaxBasicAuthCredentials` object, passed in as named parameter `tax_basic_auth_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ruby
require 'fdx_v660_api'
include FdxV660Api

client = Client.new(
  tax_basic_auth_credentials: TaxBasicAuthCredentials.new(
    username: 'Username',
    password: 'Password'
  )
)
```


