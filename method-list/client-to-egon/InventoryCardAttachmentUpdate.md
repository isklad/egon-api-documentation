# InventoryCardAttachmentUpdate

Replace the PDF of an existing product label (attachment) in place. The attachment keeps its ID, destination country and
enabled state, so it never disappears from orders being packed at that moment – prefer this method over calling
[InventoryCardAttachmentDelete](InventoryCardAttachmentDelete.md) followed by
[InventoryCardAttachmentCreate](InventoryCardAttachmentCreate.md).

The destination country cannot be changed. To move a label to another country, delete it and create a new one.

## :arrow_forward: Input parameters:

| parameter         |  |  |   format   | allowed values |     mandatory      | description                                                                                      |
|:------------------|--|--|:----------:|:--------------:|:------------------:|:-------------------------------------------------------------------------------------------------|
| `attachment_id`   |  |  | (Integer)  |       -        | :heavy_check_mark: | ID of the attachment to update (see [InventoryCardAttachmentList](InventoryCardAttachmentList.md)) |
| `pdf_base64`      |  |  |  (String)  |       -        | :heavy_check_mark: | The new PDF file content, base64 encoded. Must be a valid PDF                                     |
| `pdf_name`        |  |  |  (String)  |       -        | :heavy_check_mark: | Original file name of the new PDF                                                                 |
| `attachment_type` |  |  | (Integer)  |       -        |         -          | New [attachment (label) type](InventoryCardAttachmentTypeList.md) ID; omit to keep the current one |

### Sample request

```json
{
  "auth": {
    "auth_id": "AUTH_ID",
    "auth_key": "AUTH_KEY",
    "auth_token": "AUTH_TOKEN"
  },
  "request": {
    "req_method": "InventoryCardAttachmentUpdate",
    "req_data": {
      "attachment_id": 9876,
      "pdf_base64": "JVBERi0xLjcKJ...==",
      "pdf_name": "label-sk-v2.pdf"
    }
  }
}
```

## :arrow_forward: Output parameters:

| parameter       |  |  |   format   | description                                      |
|:----------------|--|--|:----------:|:-------------------------------------------------|
| `attachment_id` |  |  | (Integer)  | ID of the updated attachment (same as requested) |

### Sample response

```json
{
  "auth_status": 201,
  "auth_status_message": "201: Auth Accepted",
  "resp_code": 402,
  "resp_note": "402: Entry Updated",
  "response": {
    "resp_code": 402,
    "resp_message": "402: Entry Updated",
    "resp_data": {
      "attachment_id": 9876
    }
  }
}
```

### Error responses

A `301: Bad Request` is returned in the following cases. The original attachment is left untouched.

- Missing or invalid required parameters
- The attachment does not exist, or does not belong to the authenticated client
- Invalid `attachment_type` (unknown or disabled)
- Invalid PDF format / failed to store the attachment

```json
{
  "auth_status": 201,
  "auth_status_message": "201: Auth Accepted",
  "resp_code": 301,
  "resp_note": "301: Bad Request",
  "response": {
    "resp_code": 301,
    "resp_message": "301: Bad Request",
    "resp_data": {
      "error": "Invalid PDF format"
    }
  }
}
```
