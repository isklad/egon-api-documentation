# MyOrderClaimStatusList

List the MyOrder claim and return statuses. The `id` is the value used by
[`ChangeClaimStatus`](ChangeClaimStatus.md) and delivered in the
[`MyOrderClaimUpdate`](../egon-to-client/MyOrderClaimUpdate.md) callback.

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
    "req_method": "MyOrderClaimStatusList",
    "req_data": {}
  }
}
```

## :arrow_forward: Output parameters:

| parameter        |        |  |  format   | description                             |
|:-----------------|:-------|--|:---------:|:----------------------------------------|
| `claim_statuses` |        |  |  (Array)  | List of claim and return statuses       |
|                  | `id`   |  | (Integer) | Claim status ID                         |
|                  | `name` |  | (String)  | Status name in your API language        |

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
      "claim_statuses": [
        {
          "id": 1,
          "name": "New claim (pending)"
        },
        {
          "id": 4,
          "name": "Refunded"
        }
      ]
    }
  }
}
```

> :warning: [`ChangeClaimStatus`](ChangeClaimStatus.md) accepts only a subset of these — see that method for which
> transitions are allowed.
