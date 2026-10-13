<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/images/logo_white.png">
  <img alt="logo" src="assets/images/logo_black.png">
</picture>

# Documentation for the EGON RestAPI client

The API Client Web Service is intended for [isklad.com](https://isklad.com) clients who need to transfer data
between their information system (e-commerce) and isklad.com's information system (called **EGON**) via this service.

The API is implemented on isklad.com and is accessible via the Internet. Provides a set of methods for exchanging
storage card data, orders, shipping methods, payments, invoices, etc ...

The documentation contains a detailed description of each available method with the following details:

- Description of input parameters and their values
- Sample request
- Description of output parameters and their values
- Sample Response

The isklad.com project is constantly developing and the set of methods is being continuously complemented by other new
services. For this reason, the most up-to-date version of this documentation, which is provided by your isklad.com
merchant, is necessary to implement.

## Subscribe for future changes ![recommended](assets/images/recommended.png)

Please subscribe :eyes: :thumbsup: to this repository and stay informed about our future changes.
See more at [Managing subscriptions and notifications on GitHub](https://docs.github.com/en/account-and-profile/managing-subscriptions-and-notifications-on-github)

## ![deprecated](assets/images/deprecated.png) XML feeds are being removed

All public XML feeds served from `https://api.isklad.com/xml-feed/` will be switched off after **31 December 2026**,
and the `PRICE` element has already been removed from `delivery.xml`. If your integration downloads any of them, see
[XML feeds are being removed](deprecated/xml-feeds.md) for the replacement API method of each feed.

## Table of contents:

- **Examples**
    - [Create a regular order](examples/orders-fulfilled-by-isklad.md) - if the fulfillment process is **managed by iSklad**
    - [Create a shipment/label](examples/orders-fulfilled-by-client.md) - if the fulfillment process is **managed by an external company, or client himself**
- **Integration manuals**
    - [Client-> EGON](integration/client-to-egon.md)
    - [EGON-> Client](integration/egon-to-client.md)
    - [Response and error codes](code-lists/response-codes.md)

- **Method list Client -> EGON**

    - *Orders*
        - [CreateNewOrder](method-list/client-to-egon/CreateNewOrder.md)
        - [StornoOrder](method-list/client-to-egon/StornoOrder.md)
        - [GetOrderStatus](method-list/client-to-egon/GetOrderStatus.md)
        - [GetOrderInventoryExpiration](method-list/client-to-egon/GetOrderInventoryExpiration.md)

    - *Products and stock*
        - [UpdateInventoryCard](method-list/client-to-egon/UpdateInventoryCard.md)
        - [InventoryDetail](method-list/client-to-egon/InventoryDetail.md)
        - [InventoryCardExpiration](method-list/client-to-egon/InventoryCardExpiration.md)
        - [StockMovements](method-list/client-to-egon/StockMovements.md)
        - [ShipmentNotify](method-list/client-to-egon/ShipmentNotify.md)
        - [CreateSupplier](method-list/client-to-egon/CreateSupplier.md)
        - [CreateProducer](method-list/client-to-egon/CreateProducer.md)

    - *Product label attachments*
        - [InventoryCardAttachmentCreate](method-list/client-to-egon/InventoryCardAttachmentCreate.md)
        - [InventoryCardAttachmentUpdate](method-list/client-to-egon/InventoryCardAttachmentUpdate.md)
        - [InventoryCardAttachmentList](method-list/client-to-egon/InventoryCardAttachmentList.md)
        - [InventoryCardAttachmentDelete](method-list/client-to-egon/InventoryCardAttachmentDelete.md)
        - [InventoryCardAttachmentTypeList](method-list/client-to-egon/InventoryCardAttachmentTypeList.md)

    - *Shipping and packing*
        - [DeliveryList](method-list/client-to-egon/DeliveryList.md)
        - [ShippingOptions](method-list/client-to-egon/ShippingOptions.md)
        - [PackingOptions](method-list/client-to-egon/PackingOptions.md)
        - [TrackingStatusList](method-list/client-to-egon/TrackingStatusList.md)

    - *Claims and MyOrder*
        - [ChangeClaimStatus](method-list/client-to-egon/ChangeClaimStatus.md)
        - [CreateMyOrderOTP](method-list/client-to-egon/CreateMyOrderOTP.md)
        - [MyOrderClaimStatusList](method-list/client-to-egon/MyOrderClaimStatusList.md)
        - [MyOrderClaimItemTypeList](method-list/client-to-egon/MyOrderClaimItemTypeList.md)

    - *Settlements*
        - [SettlementList](method-list/client-to-egon/SettlementList.md)
        - [SettlementItems](method-list/client-to-egon/SettlementItems.md)
        - [SettlementItemDetail](method-list/client-to-egon/SettlementItemDetail.md)

    - *Account setup*
        - [CreateEshopSetting](method-list/client-to-egon/CreateEshopSetting.md)
        - [PlatformList](method-list/client-to-egon/PlatformList.md)

    - *Reference data*
        - [CountryList](method-list/client-to-egon/CountryList.md)
        - [PaymentList](method-list/client-to-egon/PaymentList.md)
        - [OrderStatusList](method-list/client-to-egon/OrderStatusList.md)

- **Method list EGON -> Client**
    - [GetInvoiceUrl](method-list/egon-to-client/GetInvoiceUrl.md)
    - [InventoryStatusUpdate](method-list/egon-to-client/InventoryStatusUpdate.md)
    - [ShipmentNotifyConfirm](method-list/egon-to-client/ShipmentNotifyConfirm.md)
    - [WriteOrderStatus](method-list/egon-to-client/WriteOrderStatus.md)
    - [MyOrderClaimUpdate](method-list/egon-to-client/MyOrderClaimUpdate.md)
    - [GetShippingLabel](method-list/egon-to-client/GetShippingLabel.md)

- **Code lists** ![deprecated](assets/images/deprecated.png) — being [replaced by API methods](deprecated/static-code-lists.md)
    - [Country list](code-lists/country-list.md)
    - [Attachment type list](code-lists/attachment-type-list.md)
    - [Order status list](code-lists/order-statuses.md)
    - [Package tracking code list](code-lists/package-tracking-codes.md)
    - [MyOrder claim status list](code-lists/myorder_claim_statuses.md)
    - [MyOrder claim item type list](code-lists/myorder_claim_item_types.md)
    - [Payment method list](code-lists/payment-method-list.md)
    - [Transport type list](code-lists/transport-type-list.md)

- **Deprecations**
    - [XML feeds are being removed](deprecated/xml-feeds.md)
    - [Static code lists are being replaced by API methods](deprecated/static-code-lists.md)

