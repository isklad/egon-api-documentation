# StockMovements

List the stock movements for the specified date range.

Movements are aggregated per document and inventory. Missing items are listed as separate outgoing rows, one per time
they were reported (`created_at`).

## :arrow_forward: Input parameters:

| parameter       |          |      |   format   | allowed values |     mandatory      | description        |
|:----------------|:---------|------|:----------:|:--------------:|:------------------:|:-------------------|
| `datetime_from` |          |      | (DateTime) |       -        | :heavy_check_mark: | format Y-m-d H:i:s |
| `datetime_to`   |          |      | (DateTime) |       -        | :heavy_check_mark: | format Y-m-d H:i:s |

### Sample request

#### Minimal

```json
{
  "auth": {
    "auth_id": "AUTH_ID",
    "auth_key": "AUTH_KEY",
    "auth_token": "AUTH_TOKEN"
  },
  "request": {
    "req_method": "StockMovements",
    "req_data": {
      "datetime_from": "2024-06-01 00:00:00",
      "datetime_to": "2024-06-01 23:59:59"
    }
  }
}
```

## :arrow_forward: Output parameters:

| parameter            |                         |        |     format     | description                                    |
|:---------------------|:------------------------|--------|:--------------:|:-----------------------------------------------|
| `created_at`         |                         |        |   (DateTime)   | format Y-m-d H:i:s                             |
| `inventory`          |                         |        |    (Object)    | Inventory details                              |
|                      | `inventory_id`          |        |   (Integer)    | ID of the movement inventory                   | 
|                      | `barcode`               |        |    (String)    | barcode of the movement inventory              | 
|                      | `item_id`               |        |    (String)    | ITEM_ID of the paired inventory                | 
|                      | `catalog_nr`            |        |    (String)    | Catalog number of the paired inventory         | 
|                      | `inventory_name`        |        |    (String)    | Name of the paired inventory                   |
| `document`           |                         |        |    (Object)    | Movement document details                      |
|                      | `id`                    |        |   (Integer)    | Document ID                                    |
|                      | `type_name`             |        |    (String)    | Document type name                             |
|                      | `source`                |        |   (Integer)    | Document source ID (package, order, ...)       |
|                      | `direction`             |        |    (String)    | in/out                                         |
| `count`              |                         |        |   (Integer)    | inventory movement count                       |
| `smallest_count`     |                         |        |   (Integer)    | [^1] smallest inventory movement count         |
| `in_package_box_id`  |                         |        | (Integer/null) | package box id - in case of incoming products  |
| `in_package_box_ean` |                         |        | (String/null)  | package box ean - in case of incoming products |
| `in_package_details` |                         |        | (Object/null)  | package details - in case of incoming products |
|                      | `id`                    |        |   (Integer)    | package id                                     |
|                      | `supplier_id`           |        | (Integer/null) | supplier id                                    |
|                      | `supplier_name`         |        | (String/null)  | supplier name                                  |
|                      | `shipping_company_id`   |        | (Integer/null) | shipping company id                            |
|                      | `shipping_company_name` |        | (String/null)  | shipping company name                          |
| `counterparty_type`  |                         |        | (String/null)  | [^2] `supplier`, `customer`, `other` or `null` |
| `order`              |                         |        | (Object/null)  | [^3] customer order of the movement            |
|                      | `id`                    |        |   (Integer)    | order ID                                       |
|                      | `original_order_id`     |        |    (String)    | order number from your shop                    |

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
      "stock_movements": [
        {
          "created_at": "2024-06-01 12:00:00",
          "inventory": {
            "inventory_id": 123,
            "barcode": "654654654",
            "item_id": "ITEM_ID",
            "catalog_nr": "CATALOG_NR",
            "inventory_name": "INVENTORY_NAME"
          },
          "document": {
            "id": 123,
            "type_name": "TYPE_NAME",
            "source": 123,
            "direction": "in"
          },
          "count": 1,
          "smallest_count": 10,
          "in_package_box_id": 123,
          "in_package_box_ean": "IN_PACKAGE_BOX_EAN",
          "in_package_details": {
            "id": 123,
            "supplier_id": 12,
            "supplier_name": "SUPPLIER_NAME",
            "shipping_company_id": null,
            "shipping_company_name": null
          },
          "counterparty_type": "supplier",
          "order": null
        },
        {
          "created_at": "2024-06-01 15:30:00",
          "inventory": {
            "inventory_id": 123,
            "barcode": "654654654",
            "item_id": "ITEM_ID",
            "catalog_nr": "CATALOG_NR",
            "inventory_name": "INVENTORY_NAME"
          },
          "document": {
            "id": 124,
            "type_name": "TYPE_NAME",
            "source": 456,
            "direction": "out"
          },
          "count": 1,
          "smallest_count": 1,
          "in_package_box_id": null,
          "in_package_box_ean": null,
          "in_package_details": null,
          "counterparty_type": "customer",
          "order": {
            "id": 456,
            "original_order_id": "ORIGINAL_ORDER_ID"
          }
        }
      ]
    }
  }
}
```

[^1]: - count in the smallest unit of the paired inventory. Products stocked in larger packages (e.g. cartons) are later
split into single pieces, so to track stock levels sum `smallest_count` per `item_id`, not `count` per `inventory_id`.
We recommend downloading the movements daily and keeping your own running stock levels from them.
[^2]: - `supplier` - incoming stock from a supplier (see `in_package_details`); `customer` - outgoing shipment of a
customer order or incoming return of a customer order (see `document.direction` and `order`); `other` - incoming stock
from another sender; `null` - movements without a counterparty (missing items, consumables)
[^3]: - filled for `customer` movements only; no personal data of the customer is exported, use `original_order_id` to
look the order up in your shop
