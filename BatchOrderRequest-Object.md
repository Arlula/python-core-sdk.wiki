# Description

This page details the `BatchOrderRequest` class. Instances of this class can be used along with the [`ArchiveAPI.batch_order()`](https://github.com/Arlula/python-core-sdk/wiki/ArchiveAPI#batch_order) method to order numerous imagery results from the Arlula API at once. Every method of the `BatchOrderRequest` class returns the `self` reference, allowing operations on it to be [chained](https://en.wikipedia.org/wiki/Builder_pattern).

# Members

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `orders` | `List[`[`OrderRequest`](https://github.com/Arlula/python-core-sdk/wiki/OrderRequest-Object)`]` | required | The results to purchase. |
| `webhooks` | `List[str]` | `[]` | Any webhooks to be notified when the imagery is available for download |
| `emails` | `List[str]` | `[]` | Any emails to be notified when the imagery is available for download |
| `team` | `str` | `None` | The UUID of the team to assign this order to. |
| `payment` | `str` | `None` | The UUID of the payment method to use for this order (if a paid order). |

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

## `set_team()`

Sets the team to assign the order to.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `team` | `str` | required | The UUID of the team to assign this order to. |

### Return value 

Returns the `self` reference.

## `set_payment()`

Sets the payment method for this order.

### Arguments

| Name | Type | Default Behaviour | Description |
|----------|-------------|------|------|
| `team` | `str` | required | The UUID of the payment method to use for this order. |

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