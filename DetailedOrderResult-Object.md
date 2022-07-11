# Description

This page details the `DetailedOrderResult` Object. It is returned when ordering an object or using the OrdersAPI `get` method. It is the same as the [`OrderResult`](https://github.com/Arlula/python-core-sdk/wiki/OrderResult-Object/) object except it includes a list of [`Resource`](https://github.com/Arlula/python-core-sdk/wiki/DetailedOrderResult-Object/#resource) objects indicating resources available for download. It is a dataclass with no methods, only members.

# Members

| Name | Type | Description |
|----------|------|------|
| `id` | `str` | ID to uniquely identify the order |
| `created_at` | `datetime` | Datetime the order was created at |
| `updated_at` | `datetime` | Datetime of the last update to the order |
| `supplier` | `str` | Supplier providing the imagery |
| `ordering_id` | `str` |  ID used to order the imagery | 
| `scene_id` | `str` |  Suppliers scene ID to identify the order |
| `status` | `str` | Current status of the order |
| `total` | `str` | Total price of the order in US cents |
| `type` | `int` |  Order type designation |
| `expiration` | `str` | Timestamp for order expiration |
| `resources` | [`Resource`](https://github.com/Arlula/python-core-sdk/wiki/DetailedOrderResult-Object/#resource) | Resources available for download |

# Internal Classes

## `Resource`

See the [Arlula API documentation](https://www.arlula.com/documentation/#ref-resource) for more details on resource types.

### Members

| Name | Type | Description |
|----------|------|------|
| `id` | `str` | ID to uniquely identify the resource |
| `created_at` | `datetime` | Datetime at which the order was created |
| `updated_at` | `datetime | Datetime of the last update to the order |
| `order` | `str` | ID of the order to which this resource belongs |
| `name` | `str` | Name of the resource (often a filename) |
| `type` | `str` |  Legacy type of resource|
| `format` | `str` |  MIME type of the file, such as image/png, or application/json |
| `roles` | `List[str]` | List of roles this file fills in hierarchial order from general to specific |
| `size` | `int` | File size in bytes |
| `checksum` | `str` | Checksum for the file to facilitate integrity checking |