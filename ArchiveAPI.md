# Description

The `ArchiveAPI` object allows for access to searching and ordering methods.

# Methods

## `search()`

Used to execute [`SearchRequest`](https://github.com/Arlula/python-core-sdk/wiki/SearchRequest-Object) objects.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `request` | [`SearchRequest`](https://github.com/Arlula/python-core-sdk/wiki/SearchRequest-Object) | required | The search to execute |

### Return Value

Returns a `list` of [`SearchResult`](https://github.com/Arlula/python-core-sdk/wiki/SearchResult-Object) objects.

## `order()`

Used to execute [`OrderRequest`](https://github.com/Arlula/python-core-sdk/wiki/OrderRequest-Object) objects. Note: some scenes may require payment.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `request` | [`OrderRequest`](https://github.com/Arlula/python-core-sdk/wiki/OrderRequest-Object) | required | The order to execute |

### Return Value

Returns an [`OrderResult`](https://github.com/Arlula/python-core-sdk/wiki/OrderResult-Object)

# Examples

A [`SearchRequest`](https://github.com/Arlula/python-core-sdk/wiki/SearchRequest-Object) can be executed as follows. Note: an [`ArlulaAPI`](https://github.com/Arlula/python-core-sdk/wiki/ArlulaAPI-Object) object and [`Session`](https://github.com/Arlula/python-core-sdk/wiki/Session-Object) ​will need to have been created.

```python
arlula_session = arlulacore.Session("key, "secret")

api = arlulacore.ArlulaAPI(arlula_session)

archive = api.archiveAPI()

# Search for imagery around sydney between 2020-Jan-1 and 2020-Feb-1
# With at most 10m resolution
search_result = archive.search(
    arlulacore.SearchRequest(
        start=date(2020, 1, 1), 
        gsd=10,
    )
    .set_point_of_interest(-33.8688, 151.2093)
    .set_end(date(2020, 2, 1))
)
```

A result from above can be ordered by adding on of it's licenses (whichever is applicable to your use case), one of its bundles, and `orderingID`to a [`OrderRequest`](https://github.com/Arlula/python-core-sdk/wiki/OrderRequest-Object) object.

```python
# Order a specific image from the archive, using the id from above, and (optionally) 
# email jane.doe@gmail.com and john.smith@gmail.com when it is complete.
order_result = archive.order(
    arlulacore.OrderRequest(
        id="ca...01",
        eula="https://ww....com",
        bundleKey="d...t",
    )
    .set_emails(["john.smith@gmail.com", "jane.doe@gmail.com"])
)
```