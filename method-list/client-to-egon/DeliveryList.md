# DeliveryList

List the shipping companies **enabled for your account**. Use the returned `id` as the `delivery_id` parameter of
[`ShippingOptions`](ShippingOptions.md) to get the countries, pickup points and your own prices for a given carrier,
and as the `delivery_id` of [`CreateNewOrder`](CreateNewOrder.md).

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
    "req_method": "DeliveryList",
    "req_data": {}
  }
}
```

## :arrow_forward: Output parameters:

| parameter    |                             |  |      format      | description                                                            |
|:-------------|:----------------------------|--|:----------------:|:-----------------------------------------------------------------------|
| `deliveries` |                             |  |     (Array)      | Shipping companies enabled for your account                            |
|              | `id`                        |  |    (Integer)     | Shipping company ID, use it as `delivery_id`                           |
|              | `name`                      |  |     (String)     | Shipping company name in your API language                             |
|              | `image`                     |  | (String/`null`)  | URL of the carrier logo, `null` when no logo is set                    |
|              | `transfer_type`             |  | (Integer/`null`) | [Transport type](../../code-lists/transport-type-list.md) ID           |
|              | `transfer_type_name`        |  | (String/`null`)  | Transport type name                                                    |
|              | `cod_availability`          |  |    (Boolean)     | Whether cash on delivery is supported                                  |
|              | `card_payment_availability` |  |    (Boolean)     | Whether card payment on delivery is supported                          |
|              | `cod_transfer_days`         |  |    (Integer)     | Number of days the carrier needs to transfer the collected COD amount  |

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
      "deliveries": [
        {
          "id": 6,
          "name": "Slovak Parcel Service",
          "image": "https://media.isklad.com/delivery/sps.png",
          "transfer_type": 1,
          "transfer_type_name": "Balík",
          "cod_availability": true,
          "card_payment_availability": true,
          "cod_transfer_days": 14
        },
        {
          "id": 14,
          "name": "Packeta SR - Parcelshops",
          "image": "https://media.isklad.com/delivery/packeta.png",
          "transfer_type": 4,
          "transfer_type_name": "Balík na výdajné miesto",
          "cod_availability": true,
          "card_payment_availability": false,
          "cod_transfer_days": 7
        }
      ]
    }
  }
}
```

When no shipping company is enabled for your account, an empty list is returned with the `404: Content Not Found`
response code. If you expect a carrier that is not listed, contact our customer support.
