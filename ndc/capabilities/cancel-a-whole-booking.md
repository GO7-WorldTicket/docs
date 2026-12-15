---
layout: go7
title: Cancel a whole booking
---

# Cancel a whole booking

**Definition.** Cancel every flight on an order and settle the result.

**Preconditions.** A paid, confirmed order and current `PaxID` values. An order on hold cannot be cancelled.

**Process.** `OrderRetrieve` → `OrderReshop` → `OrderChange` → `OrderRetrieve`

**Post condition.**
- *Success:* the order is cancelled.
- *Failure:* the fare does not permit cancellation, or the order is already cancelled.

**Messages.** [Order Reshop → Cancel order](../endpoints/orderreshop.md#orderreshop-cancel-order), [Order Change → Cancel](../endpoints/orderchange.md#orderchange-cancel).

**Notes.** This flow has no `OrderQuote` — `OrderChange` accepts the cancel offer from `OrderReshop` directly.

**Availability.** Available on SMS and AeroCRS — see [Availability by PSS](../NDC_PARTNER_GUIDE.md#availability-by-pss).

---

[All capabilities](../NDC_PARTNER_GUIDE.md#capabilities) · [NDC Partner Guide](../NDC_PARTNER_GUIDE.md)
