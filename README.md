# Same Stock, Better Service: Reorder Point Optimization Before a Warehouse Move

Capstone project for the B.S. in Data Analytics at Franklin University (DATA 495). Built on real purchasing and inventory data from a mid-size equipment manufacturer. **No company data is included in this repository.** Part and vendor identities were masked, and costs were scaled before analysis.

**Tools:** Python, pandas, PuLP (integer programming), bootstrap simulation, Croston's method, Monte Carlo replay, matplotlib · **Framework:** CRISP-DM

## The business problem
The company is moving one building's inventory to a new warehouse. Every part on the shelf on move day has to be counted, packed, and moved, so extra stock costs twice. Purchasing has no MRP or automatic reordering: buyers set safety stock by hand, part by part, from experience. The original question was whether reorder points could be set from data to **reduce units on hand without hurting service**.

## Data and preparation
- ERP extracts: parts master, purchase order history (2022–2025), usage (2023–2025), and year-end on-hand
- Usage combines direct shipments with parts consumed inside shipped assemblies (a BOM explosion). About half of demand came from production use.
- Train on 2023–2024 and test on 2025, so no 2025 information was used to set a policy
- Parts were split into steady parts (used in 8+ of 24 months) and intermittent parts. Steady parts were optimized; intermittent parts used Croston's method with a min/max rule.
- Lead times were measured from actual PO history, with blanket orders removed

**Finding:** system lead times run about 20% longer than actual. The gap is mostly on low-volume (C) parts. The highest-volume parts are close.

![Actual vs. system lead time by class](images/lead_time_by_class.png)

## Method
1. **Safety stock** from the standard formula with demand and lead-time variability, plus a bootstrap version that resamples actual lead times and demand (demand was not normally distributed)
2. **Optimization:** an integer program picks a service level for each part (85–99.5%) to minimize total safety stock **units** while meeting a building-wide service target
3. **Four policies compared:** today's system, an A/B/C rule of thumb (99/95/90), the formula optimizer, and the bootstrap optimizer
4. **Validation:** a weekly simulation replaying actual 2025 demand from real starting inventory, with random lead times, 100 runs

## Results
**Test 1: hit the planned service target.** Every proposed policy raised service from about 86% to about 97%, but needed 18–24% more year-end units. That's the wrong direction right before a move.

![Service vs. units at the planned target](images/full_target.png)

**Test 2: same units, spread better.** Holding today's total reorder-point units fixed, the optimizer reallocated them part by part:

- Service: **86.1% → 93.3%**
- Stockout weeks: **−32%**
- Year-end units: **+0.5%**

A simple A/B/C rule reached similar service but cut stockouts only 15%, because low-volume parts were left with no buffer. The optimizer protects that long tail.

![Same units, four policies](images/same_units.png)

**The trade-off.** Past reallocation, each extra point of service costs thousands of units. Planned and actual service meet at about a 96% target, the practical ceiling.

![Service vs. extra units](images/service_vs_units.png)

## Recommendations
1. Reallocate today's reorder points using the method: better service at the same stock
2. Review parts with no usage in three years before the move: this is where the real unit reduction is
3. Update system lead times from PO history
4. Recalculate on a schedule with a named owner, not part by part

## What I learned
- **The business question can change.** The data showed the problem wasn't *how much* stock the building held, but *how* stock levels were set.
- **Talk to the people who do the work early.** Interviews with buyers corrected a key assumption about how safety stock is used.
- **Always compare against current practice and a simple rule,** so the extra complexity has to earn its place.

---
*The notebooks and data are not public because they're built on company data. The final report is available on request.*
