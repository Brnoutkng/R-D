# RD-016 — Compact valve and elbow fit follow-up

8 December 2026 AEDT. Builds on the [measured ARB reference](README.md), which is not the production choice.

## Fit screen

The AIRSLG listing supplied by Steven depicts a 12 V G-type flying-lead 3/2 NC valve, 29.5 × 10 × 13 mm bare, 1.2 W and 0.7 mm nominal orifice. The separate single-station 1F plate is pictured as 15 × 10 × 13 mm and calls out three M5 pneumatic threads and two M3 threads. The assembled examples show pneumatic connections on an end and a side, but do not identify the physical P/A/R ports. Three M5 ports alone do not establish where the inlet is or which face can accept a gasket seal. The assembled valve/base bare cross-section is provisionally 10 × 26 mm without wires.

[SMC KQ2L04-M5G1 drawing](https://www.smcworld.com/catalog/New-products-en/mpv/es50-39-kq2g/data/es50-39-kq2g.pdf#page=9) is a compact 4 mm OD nylon push-in, M5 × 0.8 gasket-seal elbow fit reference. Use 16 mm as a screening allowance from the port face; verify the exact installed projection, hard line size, thread depth and sealing face. The measured ARB-reference elbow's 22.12 mm projection does not transfer to this fitting. Orient the release collar and line along the tube, not across it.

| Layout | Conservative rectangle | Corner span | Result vs illustrative 43 mm ID, before carrier |
| --- | ---: | ---: | --- |
| Confirmed end-facing P with straight fitting | 10 × 26 mm bare; fitting length mostly axial | 27.9 mm bare | Preferred; assemble to check wires and fittings |
| P permits elbow to project off 10 mm dimension, then line turns along tube | 26 × 26 mm | 36.8 mm | 6.2 mm nominal diameter margin; dry fit required |
| P forces elbow to project off 26 mm dimension | 10 × 42 mm | 43.2 mm | No nominal margin for carrier or wire exit |

43 mm ID is a hypothetical 45 mm OD minus two 1 mm walls, not a shop measurement. Rectangular corners are conservative. Verify actual bore through carrier and account for collet access, wire bend, free venting, retention and clearance. A simple dry-fit gauge through the actual tube is better than assuming an interference result from a rectangle.

## Sample shortlist

1. **Power Fluid FCM 10 mm, 12 V direct-acting 2/2 normally closed, flying leads, single base.** The [maker lists the family](https://www.pfcfluid.com/fcm-series-10mm-miniature-solenoid-valve/) as 2/2 or 3/2, 0–7 bar, 0.7 mm and 1.2 W in the detailed table. Prefer 2/2 for the bleed circuit: tyre pressure into marked inlet, outlet vents only when commanded, no third switching port to mistake for supply. Confirm configuration, base orientation, MOQ, landed cost and sealed fitting compatibility for the exact SKU. Advertised flow is at 6 bar, not 10 psi.
2. **AIRSLG 12 V G-type 3/2 NC + 1F.** Plausible compact sample if the seller supplies a marked base drawing or photo. Standard NC 3/2 behavior is P closed and A→R when off; powered P→A with R blocked. Tyre must be on confirmed P, not A. A is the controlled bleed to atmosphere and R must not be obstructed. The exact listing's assembled price and port map were not recovered.
3. **AirTAC 3V1-M5, 12 V flying leads.** Documented direct-acting M5 alternative with 0–0.8 MPa, 1.2 mm orifice and 2.5 W coil. Bulkier than FCM; use only as a fallback or higher-flow stationary comparison after checking the drawing and port stack. [AirTAC catalogue](https://us-en.airtac.com/upload/3V1-Series-Solenoid-Valve-202212151003216756.PDF#page=1). Do not buy an anonymous 2V025 solely by model family: some source tables show a 0.05 MPa minimum differential (~7.25 psi), too close to the bleeder's intended range.

Minimum vendor question: “Please label the pressure inlet, outlet and exhaust (if fitted) on the exact single base from the end and side. Is the inlet M5 × 0.8 with a flat gasket sealing face? Can you supply a 12 V flying-lead 2/2 normally closed valve with that base, and quote one assembled sample and 20 complete sets?”

No supplier was contacted and no purchase was made. One sample only after port orientation, dry-fit geometry and price are credible. Bench test with a stationary rated reservoir around 10 psi: compare off-power leakage against a blanked control, then verify powered opening and reseal. Follow with a stationary spare wheel for actual bleed time and pressure drop per pulse. A valve body pressure rating is not a leak specification or approval for rotating installation.
