# Description

This page details the `OrderResult` Object. It is returned when ordering a scene or listing all past orders.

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