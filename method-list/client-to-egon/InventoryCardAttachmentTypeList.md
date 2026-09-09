# InventoryCardAttachmentTypeList

List the available product label (attachment) types with their dimensions. The `id` is the value expected in the
`attachment_type` parameter of [`InventoryCardAttachmentCreate`](InventoryCardAttachmentCreate.md) and returned as
`type` by [`InventoryCardAttachmentList`](InventoryCardAttachmentList.md).

The list changes very rarely — cache it on your side instead of requesting it per upload.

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
    "req_method": "InventoryCardAttachmentTypeList",
    "req_data": {}
  }
}
```

## :arrow_forward: Output parameters:

| parameter          |             |  |  format   | description                        |
|:-------------------|:------------|--|:---------:|:-----------------------------------|
| `attachment_types` |             |  |  (Array)  | List of available attachment types |
|                    | `id`        |  | (Integer) | Attachment type ID                 |
|                    | `name`      |  | (String)  | Attachment type name               |
|                    | `width_mm`  |  | (Integer) | Label width in millimetres         |
|                    | `height_mm` |  | (Integer) | Label height in millimetres        |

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
      "attachment_types": [
        {
          "id": 2,
          "name": "40x100mm (self-adhesive label)",
          "width_mm": 40,
          "height_mm": 100
        },
        {
          "id": 3,
          "name": "A4 (plain paper)",
          "width_mm": 210,
          "height_mm": 297
        }
      ]
    }
  }
}
```

Types that are no longer offered are not returned.
