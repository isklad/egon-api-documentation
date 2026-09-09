# OrderStatusList

List the order statuses. This is the dynamic equivalent of the static
[order status list](../../code-lists/order-statuses.md) code list.

The returned `id` is the one you receive as `status_id` in [`GetOrderStatus`](GetOrderStatus.md) and in the
[`WriteOrderStatus`](../egon-to-client/WriteOrderStatus.md) callback.

The list changes very rarely — cache it on your side instead of requesting it per order.

## :arrow_forward: Input parameters:

This method has no input parameters. Send an empty `req_data` object.

### Sample request

```json
{
  "auth": {
    "auth_id": "AUTH_ID",
    "auth_key": "AUTH_KEY",
    "auth_token": "AUTH_TOKEN"
  },
  "request": {
    "req_method": "OrderStatusList",
    "req_data": {}
  }
}
```

## :arrow_forward: Output parameters:

| parameter        |        |  |  format   | description                                    |
|:-----------------|:-------|--|:---------:|:-----------------------------------------------|
| `order_statuses` |        |  |  (Array)  | List of order statuses                         |
|                  | `id`   |  | (Integer) | Order status ID, same as `status_id` elsewhere |
|                  | `name` |  | (String)  | Status name in your API language               |

### Sample response

```json
{
  "auth_status": 201,
  "auth_status_message": "201: Auth Accepted",
  "resp_code": 403,
  "resp_note": "403: Content Found",
  "response": {
    "resp_code": 403,
    "resp_message": "403: Content Found",
    "resp_data": {
      "order_statuses": [
        {
          "id": 5,
          "name": "has been shipped"
        },
        {
          "id": 6,
          "name": "is completed"
        }
      ]
    }
  }
}
```
