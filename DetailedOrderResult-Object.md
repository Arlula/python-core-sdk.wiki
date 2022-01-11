# Description

This page details the `OrderResult` Object. It is returned when ordering an object or using the OrdersAPI `get` method. It is the same as the OrderResult object except it includes a list of the Resources.

# Members

| Name | Type | Description |
|----------|------|------|
| `id` | `str` | Id to uniquely identify the order |
| `created_at` | `datetime` | datetime the order was created at |
| `updated_at` | `datetime` | datetime of the last update to the order |
| `supplier` | `str` | supplier providing the imagery |
| `imagery_id` | `str` |  ID used to order the imagery| 
| `scene_id` | `str` |  suppliers scene ID to identify the order |
| `status` | `str` | current status of the order |
| `total` | `str` | total price of the order in US cents |
| `type` | `int` |  order type designation |
| `expiration` | `str` | timestamp for order expiration |
| `resources` | `Resource` | resources available for download |

# Internal Classes

## `Resource`

### Members

| Name | Type | Description |
|----------|------|------|
| `id` | `str` | Id to uniquely identify the resource |
| `created_at` | `datetime` | Datetime at which the order was created |
| `updated_at` | `datetime | Datetime of the last update to the order |
| `order` | `str` | Id of the order to which this resource belongs |
| `name` | `str` | name of the resource (often a filename) |
| `type` | `str` |  Legacy type of resource|
| `format` | `str` |  MIME type of the file, such as image/png, or application/js
on|`roles` | `List[str]` | |
| `size` | `int` | |
| `checksum` | `str` | |