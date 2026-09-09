# PaymentList

List all payment methods known to EGON. The `id` is the value expected in the `payment_id` parameter of
[`CreateNewOrder`](CreateNewOrder.md).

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
    "req_method": "PaymentList",
    "req_data": {}
  }
}
```

## :arrow_forward: Output parameters:

| parameter  |           |  |  format   | description                                           |
|:-----------|:----------|--|:---------:|:------------------------------------------------------|
| `payments` |           |  |  (Array)  | List of payment methods                               |
|            | `id`      |  | (Integer) | Payment method ID                                     |
|            | `name`    |  | (String)  | Payment method name in your API language              |
|            | `is_paid` |  | (Boolean) | Whether the order is considered paid with this method |
|            | `is_card` |  | (Boolean) | Whether it is a card payment                          |
|            | `is_cod`  |  | (Boolean) | Whether it is a cash on delivery payment              |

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
      "payments": [
        {
          "id": 8,
          "name": "Cash on delivery (COD)",
          "is_paid": false,
          "is_card": false,
          "is_cod": true
        }
      ]
    }
  }
}
```
