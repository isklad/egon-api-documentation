# CountryList

List all countries available to clients, together with their currency. 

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
    "req_method": "CountryList",
    "req_data": {}
  }
}
```

## :arrow_forward: Output parameters:

| parameter   |            |  |  format   | description                               |
|:------------|:-----------|--|:---------:|:------------------------------------------|
| `countries` |            |  |  (Array)  | List of countries                         |
|             | `id`       |  | (Integer) | Country ID used by all other API methods  |
|             | `code`     |  | (String)  | ISO country code (e.g. `SK`)              |
|             | `name`     |  | (String)  | Country name in your API language         |
|             | `currency` |  | (String)  | Currency code of the country (e.g. `EUR`) |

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
      "countries": [
        {
          "id": 203,
          "code": "SK",
          "name": "Slovakia",
          "currency": "EUR"
        },
        {
          "id": 55,
          "code": "CZ",
          "name": "Czech Republic",
          "currency": "CZK"
        }
      ]
    }
  }
}
```

When no country is available, an empty list is returned with the `404: Content Not Found` response code.
