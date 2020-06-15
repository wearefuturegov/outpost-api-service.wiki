This endpoint allows you to search the whole list of services for matching results.

This is a partial implementation of [this Open Referral UK endpoint](https://api.porism.com/ServiceDirectoryService/swagger-ui.html#/Services).

## Request

The following query parameters are accepted:

| Parameter         | Description                                                                                                                                                                        | Example                                    |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| `taxonomies=` | Only returns services in one or more of the supplied taxonomy slugs, separated with a comma. Provide multiple independent groups of taxonomies by repeating the parameter: a result must match at least one value from each independent group to be shown.                                                                                                                | `taxonomies=5-to-7,8-to-11&taxonomy=things-to-do` |
| `keywords=`| Find services with a match in the name or description. Sorts by relevance.                                                          | `keywords=evening gym`                     |
| `location=` | Provide a string that can be geocoded into a location within the UK. Will be geocoded and used to sort results by increasing distance from that point. Overrides any existing sort order. | `location=Aylesbury`                   |
| `lat=` and `lng=` | As above, but skip the geocoding step.                                                                                                                                             | `lng=-0.78206&lat=51.612687`|
| `page=` | Move through the results, 20 at a time | `page=2` |

## Example response

```
Status: 200 OK
```
```
{
    example: "example"
}
```