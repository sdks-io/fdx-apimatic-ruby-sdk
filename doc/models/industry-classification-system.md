
# Industry Classification System

The Industry Classification System containing the industry code for customer.

| Value | Description |
|-----|-----|
| BCLASS | [Bloomberg Classification System](https://www.bloomberg.com/professional/product/reference-data/) |
| BICS | [Bloomberg Industry Classification System](https://www.bloomberg.com/professional/product/reference-data/) |
| GICS | [Global Industry Classification System](https://www.msci.com/our-solutions/indexes/gics) |
| MOODYS | Moody's Industry Classification |
| NAICS | [North American Industry Classification System](https://www.naics.com) |
| OTHER | Any other set of industry classification codes |
| SIC | [Standard Industry Classification system](https://www.osha.gov/pls/imis/sicsearch.html) |

*This model accepts additional fields of type Object.*

## Enumeration

`IndustryClassificationSystem`

## Fields

| Name |
|  --- |
| `BCLASS` |
| `BICS` |
| `GICS` |
| `MOODYS` |
| `NAICS` |
| `OTHER` |
| `SIC` |

## Example

```ruby
industry_classification_system = IndustryClassificationSystem::MOODYS
```

