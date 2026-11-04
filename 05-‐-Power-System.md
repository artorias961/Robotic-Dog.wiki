# Power System for a Quadruped Robot

> [!NOTE]
> **TODO.** This page is written when the team reaches this stage. Until then, the [Home](Home) page and the [Trade Study](01-%E2%80%90-Trade-Study) are the reference. The earlier draft is in this page's history.

**Will cover:** the bench-supply architecture, voltage limit, regenerated energy, protection and later battery operation.

## To do

- [ ] Choose the bench supply (at or below 48 V; Trade Study, section 11), the regeneration clamp or brake resistor, the fuses and the wire gauges.
- [ ] Confirm the actuator driver's 56 V maximum with the seller; the value comes from a retailer listing.
- [ ] Put motor power and logic power on separate, individually fused branches, so the emergency stop removes motor power only.
- [ ] Measure the bus voltage during hard deceleration.
- [ ] Keep 15 W in the power budget for a later lidar, as the earlier draft did.
