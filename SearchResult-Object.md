# Description

This page details the `SearchResult` object and other internal objects. It is a dataclass that has no methods, only members.

# Members

| Name | Type | Description |
|----------|-------------|------|
| `supplier` | `str` | The supplier that captured this scene |
| `eula` | `str` | The eula that you will agree to by ordering this scene |
| `id` | `str` | The id used to order this scene |
| `scene_id` | `str` | The supplier's id for this scene |
| `platform` | `str` | The platform that captured this scene |
| `date` | `datetime` | The date and time of capture |
| `center` | `CenterPoint` | The center of this scene |
| `bounding` | `List[List[float]]` | A 2D array of floats indicating corner points of the bounding box of this scene |
| `area` | `float` | The total area of the scene |
| `overlap` | `Overlap` | An object indicating information about the overlap of this scene and your search` |
| `price` | `Price` | An object indicating the price of this scene, including price per seat |
| `fulfillment_time` | `float` | An approximate time, in hours, it will take to fulfill this order | 
| `resolution` | `float` | The resolution, in meters, of this scene |
| `thumbnail` | `str` | A URL to a thumbnail of this scene. Note, this should always be inspected before purchase |
| `cloud` | `float` | The percentage of cloud coverage for the whole scene |
| `off_nadir` | `float` | The off nadir angle of the platform at time of capture, in degrees |
| `annotations` | `List[str]` | Notes of any issues processing the order, for example minimum order quantities |

# Internal Objects

This class has some internal objects, they are detailed below.

## `CenterPoint Object`

### Members

| Name | Type | Description |
|----------|-------------|------|
| `lat` | `float` | The centerpoint latitude |
| `long` | `float` | The centerpoint longitude |

## `Overlap Object`

For more details on seats, see [the Arlula API documentation](https://www.arlula.com/documentation/#overlap-object).

### Members

| Name | Type | Description |
|----------|-------------|------|
| `area` | `float` | The area of the overlap |
| `percent` | `Percent` | An object indicating the overlap percentages |
| `polygon` | `List[List[float]] | A 2D array indicating the corner points of the scene you will receive |

## `Percent Object`

### Members

| Name | Type | Description |
|----------|-------------|------|
| `scene` | `float` | The percentage of the scene covered by this order |
| `search` | `float` | The percentage of your search covered by this order |

## `Price Object`

For more details on pricing, see [the Arlula API documentation](https://www.arlula.com/documentation/#pricing-object).

### Members

| Name | Type | Description |
|----------|-------------|------|
| `base` | `float` | The base static price for the imagery, this is the portion the image will always cost |
| `seats` | `List[Seat]` | A list of details for the amount the price changes by for additional seats |


## `Seat Object`

For more details on seats, see [the Arlula API documentation](https://www.arlula.com/documentation/#pricing-object).

### Members

| Name | Type | Description |
|----------|-------------|------|
| `min` | `int` | Minimum number of seats to which this price range applies |
| `max` | `int` | Maximum number of seats to which this price range applies (0 represents no maximum) |
| `additional` | `int` | Tte additional price to be paid in this range


