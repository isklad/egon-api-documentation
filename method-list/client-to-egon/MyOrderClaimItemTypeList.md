# MyOrderClaimItemTypeList

List the MyOrder claim item types, i.e. whether a claimed item is a return or a complaint. The `id` is the value
delivered in the [`MyOrderClaimUpdate`](../egon-to-client/MyOrderClaimUpdate.md) callback.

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
    "req_method": "MyOrderClaimItemTypeList",
    "req_data": {}
  }
}
```

## :arrow_forward: Output parameters:

| parameter          |        |  |  format   | description                       |
|:-------------------|:-------|--|:---------:|:----------------------------------|
| `claim_item_types` |        |  |  (Array)  | List of claim item types          |
|                    | `id`   |  | (Integer) | Claim item type ID                |
|                    | `name` |  | (String)  | Type name in your API language    |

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
      "claim_item_types": [
        {
          "id": 1,
          "name": "Return"
        },
        {
          "id": 2,
          "name": "Complaint"
        }
      ]
    }
  }
}
```
