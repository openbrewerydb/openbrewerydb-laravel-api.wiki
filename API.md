Working on coverage for the existing `v1` API documented here https://www.openbrewerydb.org/documentation.

## Get brewery

Request type: `get`

```
http://obdb-api.alexjustesen.com/breweries/{id}
```

## Random brewery

Request type: `get`

```
http://obdb-api.alexjustesen.com/breweries/random
```

## List breweries

Request type: `get`

```
http://obdb-api.alexjustesen.com/breweries
```

### Parameters

- `page`
- `per_page` - default 50, max 500


### Filter

- Fields: `id`, `name`, `city`, `province`, `country`, `postal_code`, `type`

```
http://obdb-api.alexjustesen.com/breweries?filter[province]=Connecticut&filter[city]=Hartford
```

### Sort

Default sort order is `asc`, to use desc append a `-` to the field: example `-name`.

- Default: `name`
- Fields: `id`, `name`, `city`, `province`, `country`, `postal_code`, `type`

```
http://obdb-api.alexjustesen.com/breweries?sort=province&sort=city
```
