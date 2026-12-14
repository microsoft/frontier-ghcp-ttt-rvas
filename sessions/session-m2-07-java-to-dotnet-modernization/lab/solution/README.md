# Session M2-07 reference solution

The reference solution implements the .NET 10 vertical slice and runs a
package-free contract test executable against
`../starter/contracts/order-pricing-cases.jsonl`.

```bash
cd modern-dotnet-order-service
dotnet build
dotnet run --project OrderPricing.ContractTests
dotnet run --project OrderPricing.Api -- --urls http://localhost:5080
```

In another terminal:

```bash
curl -X POST http://localhost:5080/orders/price \
  -H 'Content-Type: application/json' \
  --data '{"customerTier":"GOLD","destination":"DOMESTIC","couponCode":"SAVE10","items":[{"sku":"SKU-RED","quantity":2,"unitPriceCents":1299},{"sku":"SKU-BLUE","quantity":1,"unitPriceCents":2499}]}'
```

Stop the API with `Ctrl+C` when the check is complete.

## Edge cases where the reference differs from Java

The reference matches Java on all five fixtures, invalid tier, destination and
coupon, empty items, overflow, and `GET` returning 405. It **treats these Java
behaviors as parser bugs** and doesn't copy them:

| Request | Java | Reference .NET |
| --- | --- | --- |
| Item keys in another order, such as `quantity` before `sku` | 400 `at least one item is required` | 200 with a priced quote |
| Negative `unitPriceCents` | 400 `at least one item is required` | 400 `item unitPriceCents cannot be negative` |
| `quantity` larger than a 32-bit integer | 400 `For input string: "…"` | 400 with an empty body |
| Malformed JSON | 400 `missing field: items` | 400 with an empty body |

A learner who decides one of these is contract can match Java instead. Accept
either choice if the learner wrote it down with a reason.
