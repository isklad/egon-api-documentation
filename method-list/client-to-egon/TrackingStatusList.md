# TrackingStatusList

List the package tracking statuses. The `id` is the value returned as `shipment_status` in the `packages[].tracking[]`
block of [`GetOrderStatus`](GetOrderStatus.md).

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
    "req_method": "TrackingStatusList",
    "req_data": {}
  }
}
```

## :arrow_forward: Output parameters:

| parameter           |        |  |  format   | description                                          |
|:--------------------|:-------|--|:---------:|:-----------------------------------------------------|
| `tracking_statuses` |        |  |  (Array)  | List of tracking statuses                            |
|                     | `id`   |  | (Integer) | Tracking status ID, same as `shipment_status`        |
|                     | `code` |  | (String)  | Short code of the status, e.g. `SD`                  |
|                     | `name` |  | (String)  | Status description in your API language              |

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
      "tracking_statuses": [
        {
          "id": 1,
          "code": "DR",
          "name": "Carrier accepted the data for the shipment"
        },
        {
          "id": 5,
          "code": "SD",
          "name": "Shipment successfully delivered"
        }
      ]
    }
  }
}
```

> :warning: `shipment_status` is the unified status. The carrier's own raw status is delivered alongside it as
> `shipment_status_delivery_company` and is **not** part of this list — every carrier uses its own values.
