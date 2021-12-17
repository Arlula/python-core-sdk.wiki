# Description

This page details the `SearchRequest` class. Instances of this class can be used along with the `ArchiveAPI.search()` method to search the Arlula API for imagery.

# Members

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `start` | `date` | required | The inclusive start date to search imagery for |
| `res` | `number` | required | The maximum resolution to return imagery for, in metres |
| `end` | `date` | 4 weeks after `start` | The inclusive end date to search imagery for |
| `lat` | `number` | N/A | The latitude of a point of interest search |
| `long` | `number` | N/A | The longitude of a point of interest search  |
| `north` | `number` | N/A | The northmost latitude of an area of interest search |
| `south` | `number` | N/A | The southmost latitude of an area of interest search |
| `east` | `number` | N/A | The eastmost longitude of an area of interest search |
| `west` | `number` | N/A | The westmost longitude of an area of interest search |
| `supplier` | `str` | All suppliers | The supplier to return results for |
| `off_nadir` | `number` | All off nadir angles | The maximum off nadir, in degrees, to return results with |
| `cloud` | `number` | All cloud coverage percentages | The maximum cloud coverage percentage to return results with |

# Methods

## `set_point_of_interest`

A method to set the latitude and longitude of the search (point of interest or POI) to desired values.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `lat` | `number` | required | The latitude of a point of interest search |
| `long` | `number` | required | The longitude of a point of interest search  |

### Return value 

Returns the SearchRequest itself.

## `set_area_of_interest`

A method to set the north, south, east and west bounding box of the search (area of interest or AOI) to desired values.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `north` | `number` | N/A | The northmost latitude of an area of interest search |
| `south` | `number` | N/A | The southmost latitude of an area of interest search |
| `east` | `number` | N/A | The eastmost longitude of an area of interest search |
| `west` | `number` | N/A | The westmost longitude of an area of interest search |

### Return value 

Returns the SearchRequest itself.

## `set_supplier`

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `start` | `str` | required | The supplier to return results for |

### Return value 

Returns the SearchRequest itself.

## `set_maximum_resolution`

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `res` | `number` | required | The maximum resolution to search for |

### Return value 

Returns the SearchRequest itself.

## `set_start`

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `start` | `date` | required | The inclusive start date to search imagery for |

### Return value

Returns the SearchRequest itself.

## `set_end`

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `end` | `date` | required | The inclusive end date to search imagery for |

### Arguments

### Return value 

Returns the SearchRequest itself.

## `set_between_dates`

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `start` | `date` | required | The inclusive start date to search imagery for |
| `end` | `date` | required | The inclusive end date to search imagery for |

### Arguments

### Return value 

Returns the SearchRequest itself.

## `set_maximum_off_nadir`

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `off_nadir` | `number` | required | The maximum off nadir, in degrees, to return results with |

### Return value 

Returns the SearchRequest itself.

## `set_maximum_cloud_cover`

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `cloud` | `number` | required | The maximum cloud coverage percentage to return results with |

### Return value 

Returns the SearchRequest itself.

# Examples

A `SearchRequest` object can be instantiated in numerous ways, firstly by basic object instantiation.

```python

# Create a search request for imagery around Sydney with 10m resolution, between the 1st of January and 1st of Feburary 2020.
r = SearchRequest(date(2020, 1, 1), 10, end=date(2020, 2, 1), lat=33.8688, long=151.2093)

```

Or a `SearchRequest` object can be instantiated using operator chaining.

```python

# Create a search request for imagery around Sydney, Australia with 50m resolution and less than 10% cloud coverage within 
# four weeeks after the 1st of January 2020
r = SearchRequest(date(2020, 1, 1), 50)
    .set_point_of_interest(33.8688, 151.2093)
    .set_maximum_cloud_coverage(10)
```

