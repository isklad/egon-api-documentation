# ShipmentNotifyConfirm

The method stores information about the notified shipment

iSklad sends it after every change of the receipt linked to the notification: a package or box is paired or unpaired,
a paired package is stocked, or an inventory card of the received goods is paired. Every request carries the complete
current state, so the last one received always replaces the previous ones.

### :lock: Closed shipment

Once every receipt belonging to the shipment is linked and stocked, the client closes the notification in the iSklad
client portal (*Shipment notifications → detail → Close shipment*). It can be closed also when goods are missing,
even when nothing has arrived at all. iSklad then sends the request once more with `shipment_closed_at` filled in,
together with the final `items` and `differences`.

- Do the final processing (final received quantities, discrepancy documents) **only when `shipment_closed_at` is filled in**.
  Requests with `shipment_closed_at: null` are intermediate states and may still change.
- After closing, the notification can no longer be paired, unpaired or edited, and no further requests are sent for
  it automatically.
- A notification with linked packages can be closed only once all of them are stocked (`shipment_confirmed_at` is filled in).
- When nothing has arrived, the closing request has an empty `items` and `paired_packages`, and `differences` list every
  notified item with `count` 0 and a negative `difference`.

## :arrow_forward: Input parameters:

| parameter               |                          | format          | description                                                                                     |
|-------------------------|--------------------------|-----------------|-------------------------------------------------------------------------------------------------|
| `shipment_notify_id`    |                          | (integer)       | Notification ID, previously received from [ShipmentNotify](../client-to-egon/ShipmentNotify.md) |
| `shipment_arrived_at`   |                          | (datetime/null) | Shipment receive date                                                                           |
| `shipment_confirmed_at` |                          | (datetime/null) | Date when all currently linked packages were stocked; it does not mean all packages are linked yet |
| `shipment_closed_at`    |                          | (datetime/null) | Date when the client closed the shipment; filled in = the quantities and differences are final  |
| `items`                 |                          | (array)         | List of received goods                                                                          |
|                         | `warehouse_inventory_id` | (integer)       | received warehouse inventory card id                                                            |
|                         | `inventory_id`           | (integer/null)  | received inventory card id                                                                      |
|                         | `ean`                    | (string)        | received inventory ean                                                                          |
|                         | `item_id`                | (integer/null)  | received inventory card item_id                                                                 |
|                         | `count`                  | (integer)       | received inventory quantity                                                                     |
| `items_notified`        |                          | (array)         | List of pre-advised items                                                                       |
|                         | `inventory_id`           | (integer/null)  | advised inventory card id                                                                       |
|                         | `item_id`                | (integer/null)  | advised inventory card item_id                                                                  |
|                         | `ean`                    | (string/null)   | advised ean                                                                                     |
|                         | `count`                  | (integer)       | advised inventory quantity                                                                      |
| `differences`           |                          | (array)         | The difference between the received and notified list of goods                                  |
|                         | `warehouse_inventory_id` | (integer/null)  | difference warehouse inventory card id                                                          |
|                         | `inventory_id`           | (integer/null)  | difference inventory card id                                                                    |
|                         | `item_id`                | (integer)       | difference inventory card item_id                                                               |
|                         | `ean`                    | (string/null)   | difference ean                                                                                  |
|                         | `count`                  | (integer)       | difference inventory quantity                                                                   |
|                         | `countNotified`          | (integer)       | difference inventory quantity notified                                                          |
|                         | `difference`             | (integer)       | difference quantity                                                                             |
| `paired_packages`       |                          | (array)         | List of paired packages/items                                                                   |
|                         | `package_id`             | (integer)       | package ID                                                                                      |
|                         | `package_box_id`         | (integer)       | package box ID                                                                                  |

### Sample request

```json
{
  "auth": {
    "auth_id": "AUTH_ID",
    "auth_key": "AUTH_KEY"
  },
  "request": {
    "req_method": "ShipmentNotifyConfirm",
    "req_data": {
      "shipment_notify_id": 1,
      "shipment_arrived_at": "2021-01-01 12:31",
      "shipment_confirmed_at": null,
      "shipment_closed_at": null,
      "items": [
        {
          "warehouse_inventory_id": 1,
          "inventory_id": null,
          "ean": "1234567890123",
          "item_id": null,
          "count": 10
        }
      ],
      "items_notified": [
        {
          "inventory_id": 1,
          "item_id": 1,
          "ean": null,
          "count": 15
        }
      ],
      "differences": [
        {
          "warehouse_inventory_id": 1,
          "inventory_id": 1,
          "item_id": 1,
          "ean": null,
          "count": 10,
          "countNotified": 15,
          "difference": -5
        }
      ],
      "paired_packages": [
        {
          "package_id": 1,
          "package_box_id": 1
        }
      ]
    }
  }
}
```

### Sample request – closed shipment with a shortage, nothing received

```json
{
  "auth": {
    "auth_id": "AUTH_ID",
    "auth_key": "AUTH_KEY"
  },
  "request": {
    "req_method": "ShipmentNotifyConfirm",
    "req_data": {
      "shipment_notify_id": 2,
      "shipment_arrived_at": null,
      "shipment_confirmed_at": null,
      "shipment_closed_at": "2026-12-10 14:05:12",
      "items": [],
      "items_notified": [
        {
          "inventory_id": 1,
          "item_id": 1,
          "ean": null,
          "count": 15
        }
      ],
      "differences": [
        {
          "warehouse_inventory_id": null,
          "inventory_id": 1,
          "item_id": 1,
          "ean": null,
          "count": 0,
          "countNotified": 15,
          "difference": -15
        }
      ],
      "paired_packages": []
    }
  }
}
```

## :arrow_forward: Output parameters:

Data obtained by decoding JSON format:

| parameter     |               | format    | description                          |
|---------------|---------------|-----------|--------------------------------------|
| `auth_status` |               | (integer) | the result code of the authorization |
| `response`    |               | (array)   | response wrapper                     |
|               | `resp_status` | (integer) | response code                        |

:bulb: The response codes correspond to the code in
the [Response and error codes](../../code-lists/response-codes.md#--resp_status-codes)
section.

### Sample response

The sample answer in the JSON format looks like this:

```json
{
  "auth_status": 1,
  "response": {
    "resp_status": 1
  }
}
```