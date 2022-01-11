# Description

The OrdersAPI object gives methods for managing existing orders.

# Methods

## `list()`

Used to list all existing orders.

### Arguments

N/A

### Return Value

Returns a `list` of [`OrderResult`](https://github.com/Arlula/python-core-sdk/wiki/OrderResult-Object) objects.

## `get()`

Used to get a specific past order by id. This reveals more information than the listing.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `id` | `str` | required | The id of the order to get. Usually in the form of a uuid |

### Return Value

Returns a [`DetailedOrderResult`](https://github.com/Arlula/python-core-sdk/wiki/OrderResult-Object) object

## `get_resource_as_file()`

Used to get a specified resource by id, and stream it to a file. 

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `id` | `str` | required | The id of the resource to get |
| `filepath` | `str` | required | The file to stream the resource to |
| `suppress` | `bool` | `False` | Determines whether or not to output information on the download progress of the file |

### Return Value

Returns a File reference to the downloaded resource. It will have it's stream reset to the start of the file and it will be opened for reading and writing.

## `get_resource_as_memory()`

Used to get a specified resource by id, and return it as an in memory buffer. Note: this is not recommended for large files. 

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `id` | `str` | required | The id of the resource to get |

### Return Value

Returns a byte array.

# Examples

A search can be executed as follows. Note a session will need to have been created.

```python
api = arlulacore.ArlulaAPI(arlula_session)

archive = api.archiveAPI()

# Search for imagery around sydney between 2020-Jan-1 and 2020-Feb-1
# With at most 10m resolution
search_result = archive.search(
    arlulacore.SearchRequest(
        start=date(2020, 1, 1), 
        res=10,
    )
    .set_point_of_interest(-33.8688, 151.2093)
    .set_end(date(2020, 2, 1))
)
```

An order can be executed as follows, by taking an id and corresponding eula from a SearchResponse object.

```python
# Order a specific image from the archive, using the id from above, and (optionally) 
# email jane.doe@gmail.com and john.smith@gmail.com when it is complete.
order_result = archive.order(
    arlulacore.OrderRequest(
        id="cade11f4-8b4d-43e1-8cb1-3bce85111a01",
        eula="Supplier's EULA",
        seats=1,
    )
    .set_emails(["john.smith@gmail.com", "jane.doe@gmail.com"])
)
```