
# Security Id Type

The source of the identifier for a security

| Value | Description |
|-----|-----|
| CINS | CUSIP International Numbering System is a global securities identification numbering system that extends CUSIP outside North America |
| CMC | Coin Market Cap |
| CME | Chicago Mercantile Exchange |
| CUSIP | Committee on Uniform Securities Identification Procedures |
| ISIN | International Securities Identification Number |
| ITSA | International Securities Identification Number Technical Committee |
| NASDAQ | National Association of Securities Dealers Automated Quotations |
| PROVIDER_CUSTOM | Data Provider Custom |
| SEDOL | Stock Exchange Daily Official List |
| SICC | Standard Identification Code for Institutional Investment |
| VALOR | SIX Swiss Exchange |
| WKN | Wertpapierkennnummer |

*This model accepts additional fields of type Object.*

## Enumeration

`SecurityIdType`

## Fields

| Name |
|  --- |
| `CINS` |
| `CMC` |
| `CME` |
| `CUSIP` |
| `ISIN` |
| `ITSA` |
| `NASDAQ` |
| `PROVIDER_CUSTOM` |
| `SEDOL` |
| `SICC` |
| `VALOR` |
| `WKN` |

## Example

```ruby
security_id_type = SecurityIdType::CME
```

