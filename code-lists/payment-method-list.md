# Payment methods

> ![deprecated](../assets/images/deprecated.png) **This static table will be removed.**
> It is a snapshot that goes out of date whenever a payment method changes.
> Call [`PaymentList`](../method-list/client-to-egon/PaymentList.md) instead — it returns the current list,
> including the `is_paid` / `is_card` / `is_cod` flags, in your API language.
> See [Static code lists are being replaced by API methods](../deprecated/static-code-lists.md).

| ID   | Description                         |
|------|-------------------------------------|
| 1    | In cash                             |
| 2    | Online payment (unprocessed)        |
| 3    | Online payment (processed)          |
| 4    | Card payment (unprocessed)          |
| 5    | Card payment (processed)            |
| 6    | Deposit                             |
| 7    | Credit                              |
| 8    | Cash on delivery (COD)              |
| 9    | Unbilled (not invoice generated)    |