This endpoint allows you to search the whole list of services for matching results.

This is a partial implementation of [this Open Referral UK endpoint](https://api.porism.com/ServiceDirectoryService/swagger-ui.html#/Services).

## Request

The following query parameters are accepted:

| Parameter         | Description                                                                                                                                                                        | Example                                    |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| `taxonomies=` | Only returns services in one or more of the supplied taxonomy slugs, separated with a comma. Provide multiple **strict** independent groups of taxonomies by repeating the parameter: a result must match at least one value from each independent group to be shown.                                                                                                                | `taxonomies=5-to-7,8-to-11&taxonomy=things-to-do` |
| `only=` | Further refine the results with special **strict** filters. Provide multiple values separated with a comma. Values of `free`, `open-weekends` and `open-after-six` are supported.  | `only=free,open-weekends` |
| `min_age=` and `max_age=` | Find services that cater for the given age range | `min_age=4` |
| `keywords=`| Find services with a match in the name or description. Sorts by relevance.                                                          | `keywords=evening gym`                     |
| `location=` | Provide a string that can be geocoded into a location within the UK. Will be geocoded and used to sort results by increasing distance from that point. Overrides any existing sort order. | `location=Aylesbury`                   |
| `lat=` and `lng=` | As above, but skip the geocoding step.                                                                                                                                             | `lng=-0.78206&lat=51.612687`|
| `page=` | Move through the results | `page=2` |
| `per_page=` | Modify the number of results per page. Defaults to 20 if not given. | `per_page=10` |

Some filters are **strict**, in that if you provide more than one, services will need to match _all_ the supplied filters to be returned, rather than the normal behaviour, which is one or more.

## Example response

```
Status: 200 OK
```
```
{
    example: "example"
}
```