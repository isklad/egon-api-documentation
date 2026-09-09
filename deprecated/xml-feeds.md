# ![deprecated](../assets/images/deprecated.png) XML feeds are being removed

**All public XML feeds served from `https://api.isklad.com/xml-feed/` will be switched off after 31 December 2026.**

If your integration downloads any of these files, migrate it to the JSON RestAPI. Every feed has a replacement method
listed below. Each feed already carries a `<DEPRECATED>` block with its replacement method name and removal date.

## Why they are going away

The XML feeds are static public files regenerated only occasionally. That has three consequences:

- **They are not your data.** The feeds are identical for everybody, so they cannot show your prices.
  The RestAPI is authenticated and answers per account.
- **They are not current.** A feed can be out of date; RestAPI methods read live data.
- **They are anonymous.** Because the files are public and unauthenticated, we cannot tell who downloads them, which
  means we cannot warn individual clients before a change.

## What replaces what

| Deprecated feed                                 | Replacement                                                           |
|:------------------------------------------------|:-----------------------------------------------------------------------|
| `xml-feed/country.xml`                          | [`CountryList`](../method-list/client-to-egon/CountryList.md)          |
| `xml-feed/payment.xml`                          | [`PaymentList`](../method-list/client-to-egon/PaymentList.md)          |
| `xml-feed/order-status.xml`                     | [`OrderStatusList`](../method-list/client-to-egon/OrderStatusList.md)  |
| `xml-feed/platform.xml`                         | [`PlatformList`](../method-list/client-to-egon/PlatformList.md)        |
| `xml-feed/delivery.xml` — shipping company list | [`DeliveryList`](../method-list/client-to-egon/DeliveryList.md)        |
| `xml-feed/delivery.xml` — carrier detail        | [`ShippingOptions`](../method-list/client-to-egon/ShippingOptions.md)  |

## How to migrate

1. Get your `auth_id`, `auth_key` and `auth_token` — see the [Client → EGON integration manual](../integration/client-to-egon.md).
2. Replace each feed download with the matching `req_method` from the table above. All the replacement methods take an
   empty `req_data` object.
3. For shipping, call `DeliveryList` first and then `ShippingOptions` for the carrier you need.
4. **Cache the results.** These lists change rarely, and the API is rate limited to **180 requests per minute** per
   account, method and IP address. Do not call them once per order.

## Questions

If something you rely on has no replacement yet, contact our customer support **before** the removal date so we
can add it in time.
