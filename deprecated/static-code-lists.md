# ![deprecated](../assets/images/deprecated.png) Static code lists are being replaced by API methods

Some of the tables under [Code lists](../README.md#table-of-contents) are hand-maintained snapshots. They are a
convenient reference, but they go out of date the moment a country, payment method, order status or shipping company
is added or renamed — and they only exist in English.

Each of them now has an API method that returns the same data live, in the language configured as **API language**
in your account. **The static tables will be removed in the future.**

| Static code list                                              | Call this instead                                                    |
|:---------------------------------------------------------------|:-----------------------------------------------------------------------|
| [Country list](../code-lists/country-list.md)                 | [`CountryList`](../method-list/client-to-egon/CountryList.md)        |
| [Payment method list](../code-lists/payment-method-list.md)   | [`PaymentList`](../method-list/client-to-egon/PaymentList.md)        |
| [Order status list](../code-lists/order-statuses.md)          | [`OrderStatusList`](../method-list/client-to-egon/OrderStatusList.md) |
| [Transport type list](../code-lists/transport-type-list.md)   | [`DeliveryList`](../method-list/client-to-egon/DeliveryList.md) |
| [Attachment type list](../code-lists/attachment-type-list.md) | [`InventoryCardAttachmentTypeList`](../method-list/client-to-egon/InventoryCardAttachmentTypeList.md) |
| [Package tracking code list](../code-lists/package-tracking-codes.md) | [`TrackingStatusList`](../method-list/client-to-egon/TrackingStatusList.md) |
| [MyOrder claim status list](../code-lists/myorder_claim_statuses.md) | [`MyOrderClaimStatusList`](../method-list/client-to-egon/MyOrderClaimStatusList.md) |
| [MyOrder claim item type list](../code-lists/myorder_claim_item_types.md) | [`MyOrderClaimItemTypeList`](../method-list/client-to-egon/MyOrderClaimItemTypeList.md) |

These lists change rarely — cache the API result on your side instead of requesting it per order. The API is rate
limited to **180 requests per minute** per account, method and IP address.
