Working on coverage for the existing `v1` API documented here https://www.openbrewerydb.org/documentation.

## About

Returns information on the API including count of breweries in the database and the last time the dataset was updated.

Request type: `get`

```
http://obdb-api.alexjustesen.com/v1/about
```

## Get brewery

Request type: `get`

```
http://obdb-api.alexjustesen.com/v1/breweries/{id}
```

## Random brewery

Request type: `get`

```
http://obdb-api.alexjustesen.com/v1/breweries/random
```

## List breweries

Request type: `get`

```
http://obdb-api.alexjustesen.com/v1/breweries
```

### Parameters

- `page`
- `per_page` - default 50, max 500


### Filter

- Fields: `id`, `name`, `city`, `province`, `country`, `postal_code`, `type`

```
http://obdb-api.alexjustesen.com/v1/breweries?filter[province]=Connecticut&filter[city]=Hartford
```

### Sort

Default sort order is `asc`, to use desc append a `-` to the field: example `-name`.

- Default: `name`
- Fields: `id`, `name`, `city`, `province`, `country`, `postal_code`, `type`

```
http://obdb-api.alexjustesen.com/v1/breweries?sort=province&sort=city
```
