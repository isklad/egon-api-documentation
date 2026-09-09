# PlatformList

List the supported e-shop platforms and the current public version of the iSklad plugin for each of them.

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
    "req_method": "PlatformList",
    "req_data": {}
  }
}
```

## :arrow_forward: Output parameters:

| parameter   |           |           |     format      | description                                      |
|:------------|:----------|:----------|:---------------:|:-------------------------------------------------|
| `platforms` |           |           |     (Array)     | List of enabled e-shop platforms                 |
|             | `id`      |           |    (Integer)    | Platform ID                                      |
|             | `name`    |           |    (String)     | Platform name                                    |
|             | `image`   |           |    (String)     | URL of the platform logo                         |
|             | `plugin`  |           | (Object/`null`) | Public plugin info, `null` when no plugin exists |
|             |           | `version` |    (String)     | Current public plugin version                    |
|             |           | `link`    |    (String)     | Plugin download URL                              |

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
      "platforms": [
        {
          "id": 1,
          "name": "WooCommerce",
          "image": "https://media.isklad.com/eshop-platforms/woocommerce.png",
          "plugin": {
            "version": "2.1.0",
            "link": "https://isklad.com/plugin/woocommerce/2.1.0"
          }
        },
        {
          "id": 18,
          "name": "Other",
          "image": "https://media.isklad.com/eshop-platforms/other.png",
          "plugin": null
        }
      ]
    }
  }
}
```
