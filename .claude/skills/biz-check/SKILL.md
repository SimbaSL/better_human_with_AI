---
name: biz-check
description: Use before adding a paid service, setting a price or plan, promising makers money, or choosing a partner or vendor. Produces costs, a pricing view and partner options for Kimi to pick from.
---

# Business check

Goal: Kimi sees the money impact of a choice in one screen and picks.

## When to run
- A new paid API, model, host or SaaS
- Setting or changing plans, prices, discounts, maker pool share
- Picking a partner, vendor or open-source dependency

## Steps

1. **Costs.** Per unit (per photo, per user per month) and at 100, 1,000, 10,000 users. Use current list prices from the vendor's own pricing page; link it with the date. Show the formula.
2. **Pricing.** Compare with 2 to 3 similar products (link each). Check the brief's rule: paying never gives HP.
3. **Margin.** Price minus taxes, fees, AI and hosting cost. Flag any plan where heavy users cost more than they pay.
4. **Partners and vendors.** Official vendor tools first. Open source only if about 1k+ stars, commits in the last 3 months, an org or several maintainers, a clear licence. If nothing passes, say so and propose building it.
5. **Lock-in and exit.** One line: how hard to switch away later.

## Output

A table, then a decision via `decision-options`:

```
BIZ CHECK: <topic>
| Option | Cost at 1k users/mo | Price | Margin | Lock-in | Source |
Recommendation: <option>, because <one line>
```

Made-up numbers must be labelled "example". Never add a paid service without Kimi's approval.
