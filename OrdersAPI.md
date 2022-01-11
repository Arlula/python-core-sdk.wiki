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

All orders previously made can be retrieved by using the `list()` method. Note: an [`ArlulaAPI`](https://github.com/Arlula/python-core-sdk/wiki/ArlulaAPI-Object) object and [`Session`](https://github.com/Arlula/python-core-sdk/wiki/Session-Object) will need to have been created.

```python
arlula_session = arlulacore.Session("key, "secret")

api = arlulacore.ArlulaAPI(arlula_session)

orders = api.ordersAPI()

# List the details and status of all orders made
order_list = orders.list_orders()
```

A specific order can then be retrieved by passing its ID into the `get()` method.

```python
# Get the status and details of an order
order = orders.get(
    id="ca...01",
)
```

One of the resources can then be downloaded to a file by using the `get_resource_as_file()` method

```python
# Get a specific resource, for example thumbnails, tiffs, json metadata.
# Streams to a file and returns the file handle.
with orders.get_resource_as_file(id="b7...c4",filepath="downloads/thumbnail.jpg") as f:
    f.read(...)
```

Or it can be downloaded as a memory buffer through the `get_resource_as_memory()` method.

```python
# Get a specific resource, for example thumbnails, tiffs, json metadata.
# Returns the memory buffer of the requested resource.
# Not recommended for large files.
b = orders.get_resource_as_memory(
    id="b7adb198-3e6e-4217-9e67-fb26eb355cc4",
)

```