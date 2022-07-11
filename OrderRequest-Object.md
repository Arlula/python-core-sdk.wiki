# Description

This page details the `OrderRequest` class. Instances of this class can be used along with the [`ArchiveAPI.order()`](https://github.com/Arlula/python-core-sdk/wiki/ArchiveAPI#order) method to order imagery from the Arlula API. Every method of the `OrderRequest` class returns the `self` reference, allowing operations on it to be [chained](https://en.wikipedia.org/wiki/Builder_pattern).

# Members

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `id` | `str` | required | The id of the imagery to order. This can be taken from a SearchResponse Object |
| `eula` | `str` | required | The Href of one of the licenses available. By adding this to the order you are accepting to it's terms |
| `bundleKey` | `str` | required | The bundle you would like to order |
| `webhooks` | `List[str]` | `[]` | Any webhooks to be notified when the imagery is available for download |
| `emails` | `List[str]` | `[]` | Any emails to be notified when the imagery is available for download |

# Methods

## `add_webhook()`

Adds a specified webhook to the list of webhooks to be notified when the order is complete.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `webhook` | `str` | required | A webhook to be notified when the imagery is available for download |

### Return value 

Returns the `self` reference.

## `add_email()`

Adds a specified email to the list of emails to be notified when the order is complete.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `email` | `str` | required | A email to be notified when the imagery is available for download |

### Return value 

Returns the `self` reference.

## `set_webhooks()`

Sets the list of webhooks to be notified when the order is complete.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `webhooks` | `List[str]` | required | A list of webhooks to be notified when the imagery is available for download |

### Return value 

Returns the `self` reference.

## `set_emails()`

Sets the list of emails to be notified when the order is complete.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `emails` | `List[str]` | required | A list of emails to be notified when the imagery is available for download |

### Return value 

Returns the `self` reference.

# Examples

An `OrderRequest` Object can be instantiated in two ways, firstly through use of it's constructor

```python

order_request = arlulacore.OrderRequest("2a...5f", "https://....com", "d...t", ["https://example.com/notify"], ["example@gmail.com"])

```

Or through operator chaining

```python

order_request = arlulacore.OrderRequest("2a...5f", "https://....com", "d...t") 
    .add_webhook(["https://example.com/notify"])
    .add_email("example@gmail.com")
```