# Description

This page details the `SearchRequest` class. Instances of this class can be used along with the [`ArchiveAPI.search()`](https://github.com/Arlula/python-core-sdk/wiki/ArchiveAPI#search) method to search the Arlula API for imagery. Every method of the `SearchRequest` class returns the `self` reference, allowing operations on it to be [chained](https://en.wikipedia.org/wiki/Builder_pattern).

# Members

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `start` | `date` | required | The inclusive start date to search for imagery |
| `gsd` | `number` | required | The maximum ground sample distance to return imagery for, in metres |
| `end` | `date` | 1 week either side of `start` | The inclusive end date to search for imagery |
| `lat` | `number` | N/A | The latitude of a point of interest search |
| `long` | `number` | N/A | The longitude of a point of interest search  |
| `north` | `number` | N/A | The northmost latitude of an area of interest search |
| `south` | `number` | N/A | The southmost latitude of an area of interest search |
| `east` | `number` | N/A | The eastmost longitude of an area of interest search |
| `west` | `number` | N/A | The westmost longitude of an area of interest search |
| `polygon` | `List[List[List[number]]] \| str` | N/A | A polygon describing the area of interest. Should be convex and not self-intersecting. Accepts a 3D array of [long, lat] points or a WKT polygon.|
| `supplier` | `str` | All suppliers | The supplier to search |
| `off_nadir` | `number` | All off nadir angles | The maximum off nadir, in degrees, to search |
| `cloud` | `number` | All cloud coverage percentages | The maximum cloud coverage percentage to search |

One of the following must be provided to specify the area/point of interest:
- `lat` and `long`,
- `north`, `south`, `east`, and `west`,
- or `polygon`.

# Methods

## `set_point_of_interest()`

A method to set the latitude and longitude of the search (point of interest or POI) to desired values.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `lat` | `number` | required | The latitude of a point of interest search |
| `long` | `number` | required | The longitude of a point of interest search  |

### Return value 

Returns the `self` reference.

## `set_area_of_interest()`

A method to set the north, south, east and west bounding box of the search (area of interest or AOI) to desired values.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `north` | `number` | required | The northmost latitude of an area of interest search |
| `south` | `number` | required | The southmost latitude of an area of interest search |
| `east` | `number` | required | The eastmost longitude of an area of interest search |
| `west` | `number` | required | The westmost longitude of an area of interest search |

### Return value 

Returns the `self` reference.

## `set_polygon()`

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `polygon` | `List[List[List[number]]] \| str` | required | A polygon describing the area of interest. Should be convex and not self-intersecting. Accepts a 3D array of [long, lat] points or a WKT polygon. |

### Return value 

Returns the `self` reference.

## `set_supplier()`

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `start` | `str` | required | The supplier to search |

### Return value 

Returns the `self` reference.

## `set_maximum_gsd()`

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `gsd` | `number` | required | The maximum ground sample distance to search |

### Return value 

Returns the `self` reference.

## `set_start()`

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `start` | `date` | required | The inclusive start date to search |

### Return value

Returns the `self` reference.

## `set_end()`

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `end` | `date` | required | The inclusive end date to search |

### Arguments

### Return value 

Returns the `self` reference.

## `set_between_dates()`

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `start` | `date` | required | The inclusive start date to search |
| `end` | `date` | required | The inclusive end date to search|

### Arguments

### Return value 

Returns the `self` reference.

## `set_maximum_off_nadir()`

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `off_nadir` | `number` | required | The maximum off nadir, in degrees |

### Return value 

Returns the `self` reference.

## `set_maximum_cloud_cover()`

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `cloud` | `number` | required | The maximum cloud coverage percentage |

### Return value 

Returns the `self` reference.

# Examples

A `SearchRequest` object can be instantiated in numerous ways, firstly by basic object instantiation.

```python

# Create a search request for imagery around Sydney with 10m gsd, between the 1st of January and 1st of Feburary 2020.
r = arlulacore.SearchRequest(date(2020, 1, 1), 10, end=date(2020, 2, 1), lat=33.8688, long=151.2093)

```

Or a `SearchRequest` object can be instantiated using operator chaining.

```python

# Create a search request for imagery around Sydney, Australia with 50m gsdand less than 10% cloud coverage within 
# four weeeks after the 1st of January 2020
r = arlulacore.SearchRequest(date(2020, 1, 1), 50)
    .set_point_of_interest(33.8688, 151.2093)
    .set_maximum_cloud_coverage(10)
```

