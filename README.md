# Mail-order bookshop

A small [Blood](https://blood-lang.org/) program that sells one book by mail.
It starts with five copies, places two orders, cancels the first and ships the second.
All data lives in memory for one run.

## Run

The package pins Blood 0.0.25 and uses only the standard library.

```sh
blood check
blood test
blood run
```

```text
Order #1  Books $50.00  Discount $5.00  Wrap $6.00  Shipping $5.00  Total $56.00
Order #2  Books $50.00  Discount $0.00  Wrap $0.00  Shipping $0.00  Total $50.00
Cancelled #1. 3 copies available.
Shipped #2. 3 copies available.
```

## Shop rules

- Each copy costs $25. Members save 10% on books. Gift wrapping costs $6 per order.
- Shipping costs $5 for orders under $50 and is free from $50 up. Only the book price after discounts counts toward that threshold.
- Placing an order reserves its copies immediately. The shop rejects empty orders and requests that exceed the available stock.
- Each order number identifies one reservation. Cancelling returns the copies to stock. Shipping completes the sale. Both actions are final.

Prices are stored as integer cents. To exercise every way to split 101 copies
between two nonempty orders, run `blood test --seeds 100`.
