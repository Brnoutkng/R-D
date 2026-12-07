# RD-016 — Measured ARB 180103 and push-in elbow

**8 December 2026 AEDT · bench reference only.** Steven supplied the caliper photos below. Readings are as photographed, not manufacturing tolerances. The elbow was measured separately, not tightened into this valve. No dimensions below prove the installed unit fits.

| Reading (mm) | What the jaws are measuring | Photo |
|---:|---|---|
| 22.12 | Elbow across the thread axis to the brass shoulder/hex area; provisional installed projection, not an installed measurement | [01](01-elbow-to-shoulder-22-12.jpg) |
| ≈26 | Elbow across the push-in axis, including the red collar; glare obscures the trailing digits | [02](02-elbow-push-in-axis-approx-26.jpg) |
| 28.69 | Elbow overall across the thread axis, including exposed male thread | [03](03-elbow-over-thread-28-69.jpg) |
| 28.73 | Width across the photographed valve body / coil section; wire bend and plug not included | [04](04-arb-body-span-28-73.jpg) |
| 14.98 | Narrow span across the photographed port block | [05](05-arb-port-block-span-14-98.jpg) |
| 25.03 | Other photographed span across the port block | [06](06-arb-port-block-span-25-03.jpg) |
| — | End and side views of the port block; not a thread gauge or proof of internal porting | [07](07-arb-port-face-closeup.jpg), [08](08-arb-port-block-side-view.jpg) |
| — | Label: **ARB 180103, 0–10 bar (0–145 psi), 12 V DC 5 W, 3 WAY NC, Made in Italy** | [09](09-arb-180103-label.jpg) |
| 61.56 | Bare valve overall length as photographed, excluding loose lead/plug and air fittings | [10](10-arb-bare-length-61-56.jpg) |

## What the measurements rule in or out

- **45 mm is tube OD**, not the available bore. A 1 mm tube wall would give **43 mm ID before the carrier**, but wall and minimum clear bore remain unmeasured.
- A conservative bare rectangular cross-section using the **28.73 × 25.03 mm** measured spans has a **38.10 mm** corner diagonal, leaving **4.90 mm diametrically** in that hypothetical 43 mm bore. The spans come from different regions, so this is an envelope screen, not a measured enclosing diameter; the carrier and wire exit are still out of the calculation.
- If the elbow projects a further **22.12 mm directly across the bore** from the 28.73 mm side, the simple no-overlap stack is **50.85 mm**: **7.85 mm too large** for a 43 mm bore before any clearance. Even the 25.03 mm side plus 22.12 mm gives **47.15 mm**. The 14.98 mm local port-block side plus projection is **37.10 mm** in one direction only; combined with an assumed 25.03 mm perpendicular rectangle that is **44.75 mm** corner-to-corner. A real staggered or offset assembly can differ; none of these stacks is an installed measurement. Do not add the full 28.69 mm since some thread enters the port.
- The useful layout to investigate is a verified port/fitting orientation that puts the elbow projection primarily along the tube, or otherwise keeps both the fitting and the hard nylon line clear without forcing a 90° hose bend. The **61.56 mm** length needs its own check with fitting, tube, wire bend, plug and carrier installed. Verify the fitted projection and minimum bore at the tightest point with a dry mock-up. Thread form, pitch, seal, actual engagement and hose size are not verified here.
- Coil nameplate implies **5 W / 12 V ≈ 0.42 A per energized valve** (about **0.83 A** if two are energized simultaneously). Not a measured current and not proof of operation on a lower-voltage battery.
- Useful as a reference for a known 3-way valve and packaging test, **not a production choice** at the current sourcing cost. The smaller AIRSLG 1F candidate remains separate; do not transfer the ARB port labels or elbow thread to it. Neither valve has passed a stationary off-power hold / commanded bleed / reseal check near 10 psi in this project. Full assembly fit, retention and on-car readiness are not established.

[ARB installation guide, solenoid section](https://store.arbusa.com/content/FI_RD148.pdf#page=30) · [RD-016 project record](../../ideas/electronic-bleeders.md)
