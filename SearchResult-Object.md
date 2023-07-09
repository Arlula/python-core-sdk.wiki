# Description

This page details the `SearchResult` object and other internal objects.

## Members

| Name | Type | Description |
|----------|-------------|------|
| `supplier` | `str` | Identifies the supplier of the imagery, used in ordering the imagery |
| `id` | `str` | Ordering ID for this scene and Area Of Interest, used to order the imagery |
| `scene_id` | `str` | ID for the suppliers image capture, can be used to identify the same source imagery between searches |
| `platform` | `str` | The platform which captured the imagery, generally identifies the constellation, or specific satellite that captured the imagery. |
| `date` | `datetime` | The datetime the imagery was captured |
| `center` | [`CenterPoint`](https://github.com/Arlula/python-core-sdk/wiki/SearchResult-Object/#centerpoint-object) | Center coordinates of the imagery |
| `bounding` | `List[List[List[float]]]` | A 3D array of floats. Bounding[0] is the bounds while any other top level values are holes in that polygon. Points are denoted in [long, lat] |
| `area` | `float` | The area the scene covers in square kilometers |
| `overlap` | [`Overlap`](https://github.com/Arlula/python-core-sdk/wiki/SearchResult-Object/#overlap-object) | An object indicating information about the overlap of this scene and your search` |
| `fulfillment_time` | `float` | An approximate time, in hours, it will take to fulfill this order. 0 is instant. | 
| `gsd` | `float` | The resolution, in meters per pixel, of this scene |
| `licenses` | `List[`[`License`](https://github.com/Arlula/python-core-sdk/wiki/SearchResult-Object/#license-object)`]` | A list of licenses, one of which must be agreed to |
| `bands` | `List`[[`Band`](https://github.com/Arlula/python-core-sdk/wiki/SearchResult-Object/#band-object)] | A list of bands available |
| `bundles` | `List`[[`Bundle`](https://github.com/Arlula/python-core-sdk/wiki/SearchResult-Object/#bundle-object)] | A list of bundles available (each comprising of bands) |
| `thumbnail` | `str` | A URL to a thumbnail of this scene. Note, this should always be inspected before purchase |
| `cloud` | `float` | The percentage of cloud coverage for the whole scene |
| `off_nadir` | `float` | The off nadir angle of the platform at time of capture, in degrees |
| `annotations` | `List[str]` | Notes of any issues processing the order, for example minimum order quantities |

## Methods

### `calculate_price()`

Used to calculate the price of a license-bundle pairing. Wrapper for util.calculate_price. Raises exceptions in the case of invalid `license_href` or `license_key`

#### Arguments

| Name | Type | Description |
|----------|-------------|------|
| `license_href` | `str` | The href of the license to calculate the price for |
| `bundle_key` | `str` | The key for the bundle to calculate the price for | 

#### Return Value

A `int` indicating the price in US Dollars

# Internal Objects

This class has some internal objects, they are detailed below.

## `CenterPoint Object`

### Members

| Name | Type | Description |
|----------|-------------|------|
| `lat` | `float` | The centerpoint latitude |
| `long` | `float` | The centerpoint longitude |

## `Overlap Object`

For more details on overlap, see [the Arlula API documentation](https://www.arlula.com/documentation/#overlap-object).

### Members

| Name | Type | Description |
|----------|-------------|------|
| `area` | `float` | The area of the overlap |
| `percent` | `Percent` | An object indicating the overlap percentages |
| `polygon` | `List[List[List[float]]]` | A 3D array indicating the corner points of the scene you will receive |

## `Percent Object`

For more details on the percent object, see [the Arlula API documentation](https://www.arlula.com/documentation/#percent-object).

### Members

| Name | Type | Description |
|----------|-------------|------|
| `scene` | `float` | The percentage of the scene covered by this order |
| `search` | `float` | The percentage of your search covered by this order |

## `Band Object`

Contains information on a specific band

### Members

| Name | Type | Description |
|----------|-------------|------|
| `min` | `float` | The minimum wavelength of this band (in nanometres) |
| `max` | `float` | The maximum wavelength of this band (in nanometres) |
| `name` | `str` | The human readable descriptive name for this band |
| `id` | `str` | The id for this band that can be seen in a `Bundle` |

### Methods

#### `centre()`

##### Arguments

N/A

##### Return Value

Returns the centre of this band in nanometres (useful for FWHM)

#### `width()`

##### Arguments

N/A

##### Return Value

Returns the width of this band in nanometres (useful for FWHM)

## `License Object`

Contains information on licenses available

### Members

| Name | Type | Description |
|----------|-------------|------|
| `name` | `str` | The name for this license |
| `href` | `str` | A link to the full text for this license |
| `loading_amount` | `int` | The flat loading amount applicable for this license (in US Cents) |
| `loading_percent` | `float` | The percentage loading amount applicable for this license |

## `Bundle Object`

Contains information on bundles available

### Members

| Name | Type | Description |
|----------|-------------|------|
| `key` | `str` | The key for this band, used when ordering |
| `bands` | `List[str]` | A list of band id's that will be available when ordering this bundle |
| `price` | `int` | The price of this bundle |

