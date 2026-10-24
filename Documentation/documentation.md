# Documentation — Wireless Watchdog: CM5 Carrier Board

Last updated: 2026-10-21

This is the daily working document for current status, active blockers, and
session changes. [`Journal.md`](Journal.md) is the source of truth for verified
project decisions; update this working summary whenever a verified journal
decision changes the active design.

## Active blockers and open checks — 2026-10-21

A read-only saved-CAD netlist audit ([Journal](Journal.md), 2026-10-21)
**reopens release**. For the items below, it supersedes the 2026-10-14
"electrical/high-speed verification complete" status. Do not submit the
2026-10-15 Gerbers. Bill has deferred the fixes until later.

**Release blockers (the board will not work as saved):**

- [ ] **U3 AP2112 pinout.** The symbol labels pin 2 as EN, but the datasheet
  has pin 2 = GND, pin 3 = EN, pin 5 = VOUT. Camera pin 22 is on NC (pad 4)
  and VOUT is open. Fix the symbol, rewire, and add a 1 µF VOUT capacitor.
- [ ] **PCIe TX/RX swap.** CM5 TX (CN2-22/24) drives the Hailo PET outputs
  (M.2 43/41). After confirming the CM5 pin directions, change the mapping to
  41/43 → CN2-18/16 and 47/49 → CN2-24/22. Choose a crossing method: a 0 Ω
  bridge on L1, or an L4 via pair with an L3 GND island or stitching caps.
- [ ] After both fixes: ECO, re-route, DRC, and regenerate the
  Gerbers/drill/BOM/CPL.

**Should fix before fab:**

- [ ] Differential-pair rules: scope USB/PCIe (90 Ω) and MIPI (100 Ω)
  separately. Both rules are scoped `All`, so the CAM pairs were routed at the
  90 Ω geometry.
- [ ] CN3: the footprint/STEP is `91302-32-067RDM` but the part is `-42-`.
  Verify the mechanics against both manufacturer drawings.
- [ ] U5 MP2329: confirm procurement (it was not found on international LCSC)
  and the MP2384-named QFN land pattern.
- [ ] Programming USB (USB2): there is no ESD array on D+/D−.
- [ ] Test access: there is only one 5V test point. The planned test points
  for `3V3_HAILO`, `3V3_CAMERA`, `PERST#`, `nRPIBOOT`, and GND are absent.
- [ ] Confirm that double-sided assembly is intended (29 parts are on the
  bottom) and quoted.

**Verify / document (likely fine):**

- [ ] Power budget at simultaneous peak (~20 W at 9 V ≈ 2.3 A) versus the
  3 A fast-acting fuse and the charger/cable.
- [ ] `3V3_HAILO` effective capacitance: 2 × 22 µF 0805 X5R at 3.3 V bias
  versus TI's 44 µF effective target. Also confirm ≥10 µF is placed at U1 VIN.
- [ ] AP2112 thermal (~0.4–0.5 W at 184 °C/W) once it is correctly wired.
- [ ] Mechanical: CM5 mounting/standoffs, M.2 2242 retention screw/standoff,
  CM5 antenna keepout, and a 1:1 fit check.
- [ ] CH224A PG is unused and there are no status LEDs: accept this as a Rev A
  omission or add them.
- [ ] Bring-up: PERST# timing versus `3V3_HAILO`, 9 V PD negotiation,
  rpiboot, UART, camera, and Hailo enumeration.
- [ ] Bring the subsystem docs in line with the CAD (USB-C `C2835315`,
  capacitor substitutions, bottom-side placement).

## Current release status — 2026-10-14 (superseded in part; see above)

Bill reports routing, DRC, polygon pour, electrical testing, high-speed
verification, mechanical verification, and power verification complete. These
checks are closed in the current release checklist. This update records the
user's completion report; no new CAD inspection or test run was performed.
Earlier September/October review findings below are historical and do not
remain active blockers under this status update.

Only two workstreams remain:

1. **Finalize component sourcing.** Freeze the final manufacturer part numbers,
   supplier codes, quantities, and assembly sourcing for the complete BOM;
   implement the accepted capacitor substitutions and settle U5 procurement.
   The TI regulator candidate requires a redesign and has not been selected.
2. **Compile and review the fabrication/assembly package.** Generate all outputs
   from one saved, final design revision and verify the package contents and
   BOM/CPL consistency before submitting it for fabrication and assembly.

### Remaining checklist

- [ ] Finalize the purchasing and assembly BOM, including any supplied or
  do-not-populate parts and accepted substitutions.
- [ ] Export Gerbers for all four copper layers, solder-mask layers, applicable
  silkscreen layers, and the board outline.
- [ ] Export NC Drill data, including plated/non-plated holes and any slots
  required by the design; package it with the Gerbers in the fabrication ZIP.
- [ ] Export the final quantity-bearing BOM with designators, descriptions,
  footprints, manufacturer part numbers, and accepted supplier part codes.
- [ ] Export the CPL/pick-and-place file with designators, centroid X/Y,
  board side, and rotation; verify component orientation and placement.
- [ ] Export assembly drawings with reference designators, pin-1/polarity
  indications, and population/special assembly notes.
- [ ] Include fabrication/stackup notes and a schematic PDF for the release
  record; retain the completed DRC report with that revision.
- [ ] Review the Gerber/drill set in a viewer, reconcile the BOM and CPL,
  and assemble the final manufacturer handoff package.

No standalone OutJob or generated manufacturing exports were found in the
working project folders during this documentation pass. No exports have been
generated by this update. If final sourcing changes the circuit or PCB,
regenerate the affected checks and manufacturing outputs for the revised design.

See [the sourcing review](../Hardware/LCSC_replacement_review_2026-10-14.md)
for proposed replacements. The assembly provider has not been confirmed in
this session, so supplier-specific upload formatting remains to be finalized.

## Historical review checkpoint — 2026-09-29

The 2026-10-14 completion report supersedes these earlier release blockers.
The retained findings below are historical records, not the current task list.

<details>
<summary>Earlier electrical, layout, and procurement findings</summary>

PCB transfer and a clean compile/ECO were reported on 2026-09-19, but the
subsequent saved-CAD review reopened schematic completion. Both CM5 connectors
retain unique physical pin designators `1–100`; the selected JST GH UART is
present. The 2026-09-28 reconciliation found **43 schematic and 43 PCB
components**, with all placements represented in the saved LiveBOM's 29
catalog entries (28 distinct LCSC codes). The earlier 42-component count is a
historical snapshot. These
**open corrections and checks** remain before release:

The CM5 connector component is **not an open correction**. On 2026-09-29,
`CN1` and `CN2` were confirmed as Amphenol `10164227-1001A1RLF` / LCSC
`C6782225`; both 100-pin schematic symbols and the shared 100-pad, 0.40 mm
footprint match the manufacturer land pattern. No connector change is needed,
and both placed instances are approved for routing. Final module alignment,
clearance, and 1:1 fit remain board-level placement checks.

1. Correct the AP2112 camera LDO, now `U3` (formerly `U7`): physical pins are
   1 VIN, 2 GND, 3 EN, 4 NC, 5 VOUT. The 2026-09-24 ECO still has pad 2 on
   the input rail, pad 3 on GND, pad 4 on camera power, and pad 5 unconnected.
   Add and verify the missing output capacitor.
2. Recheck and correct the C8/C9 Hailo output connections identified in the
   2026-09-19 saved-CAD review. The Hailo buck is now `U1` (formerly `U3`).
3. Recheck programming USB signal-ground contacts under the current USB-C
   designators, `USBC 1` and `USBC2`; add or resolve USB data ESD protection.
   The prior review used `USBC1` and must not be treated as a current
   designator map.
4. Verify the placed recovery switch `SW`: the 2026-09-23 PCB ECO connects
   `CN1-93` to `SW-1` and GND to `SW-2`. Accessible placement, a labeled test
   point, and functional USB recovery remain unverified.
5. Resolve CN3's `91302-42-067RDM` part versus `91302-32-067RDM` footprint
   and 3D-model identity against the manufacturer drawings before fabrication.
6. Resolve the LiveBOM's unknown part-choice statuses, then export and review
   a quantity-bearing purchasing BoM. Its `Name`, `Source`, `Value`,
   `Comment`, and `Footprint` fields now match the placed schematic parts.
7. Verify U5's MP2329 land pattern against its manufacturer drawing. Its
   current QFN-11 footprint is named for MP2384; matching package class and
   pin functions do not by themselves certify the copper land dimensions.
8. Define and verify USB-PD startup and failure behavior: initial 5 V attach,
   successful or failed 9 V negotiation, cable removal, and negotiation
   restart. Confirm how CH224A status or another UVLO/gating method prevents a
   marginal 5 V brownout state.
9. The selected camera is the standard Raspberry Pi Camera Module 3 using the
   IMX708 sensor, not Camera Module 3 Wide. Verify its two-lane cable path,
   FPC contact orientation, current requirement, module clearance, and
   camera-control mapping. Close the camera load and AP2112 thermal assessment.
10. Complete the simultaneous CM5/Hailo/camera peak-power budget, converter
    losses, startup transients, fuse derating, charger capability, and cable
    capability.
11. The PCB now has an approximately 100 mm x 60 mm working outline and all 43
    components are inside it, but the mechanical envelope is not frozen.
    Verify mounting holes, CM5 and M.2 retention, connector edges,
    camera-cable access, antenna keepout, heatsink access, cooling, and a 1:1
    fit check before release.
12. The four-layer stack and basic clearance/width/via rules are configured,
    and stackup-based impedance profiles were reported as calculated. Complete
    and verify the locked high-speed PCB rules: three PCIe pairs at
    90 ohms differential, five MIPI CSI-2 pairs at 100 ohms differential, and
    the programming USB 2.0 pair at 90 ohms differential. Define all nine pair
    objects, populate their classes, connect the routing rules to the impedance
    profiles, and confirm the calculated geometry with JLCPCB. Also define
    skew, reference-plane, power-current, clearance, and edge constraints.
    Release requires reviewed ERC/ECO/DRC, return-path and plane review,
    connector pad maps, mechanical fit, BoM/CPL, fabrication and drill outputs.
13. Confirm assembly support for the fine-pitch and mechanically supported
    connectors, then recheck stock and approved alternates when the BoM is
    stable.

Verify every corrected physical pad net after a fresh ECO. The documentation
reviews did not run Altium ERC or DRC.

**Proposed only:** replace C4 `C466768` with Basic `C14663`, and R1 `C2770993`
with Basic `C23212`. R1's automotive qualification is not retained; confirm it
is unnecessary and recheck stock/assembly classification before selection.
No BOM substitution has been implemented. The current unresolved validation
tasks are listed above, and the
[subsystem dashboard](Schematic-Subsystems/README.md) gives the working order.

</details>

## Historical design summary — prior saved-CAD observations

The electrical findings below come from earlier reviews and are retained for
re-verification; this routing audit does not establish that they are still
present or that they have been corrected. The October 9 audit supersedes the
older no-routing/no-pair-object status.


The TPS54302 `3V3_HAILO` buck, AP2112 `3V3_CAMERA` LDO, Hailo M.2-to-CM5 PCIe
interface, and 22-pin CSI-to-CM5 interface are drawn. The camera subsystem is
not complete because U3 is wired incorrectly, its output capacitor is missing,
and cable orientation and layout checks remain open. The M.2 link
uses PCIe lane 0, reference clock, `PERST#`, and `CLKREQ#`; lane 1,
`PEWAKE#`, CM5 `PCIE_nWAKE`, and CM5 `PCIE_PWR_EN` are intentionally unused
in Rev A. The CSI interface wires all four MIPI0 data lanes, MIPI0 clock,
`SCL0`/`SDA0`, `CAM_GPIO0`/`CAM_GPIO1`, `3V3_CAMERA`, and grounds. The
authoritative MIPI0 CM5 pins are 115/117, 121/123, 127/129, 133/135, and
139/141; pin 141 is lane 3 positive, not lane 0 negative.

The high-speed routing targets were verified against the current official CM5
datasheet on 2026-09-28. The three used PCIe pairs (TX, RX, and reference
clock) require 90 ohms differential routing; the four MIPI data pairs and MIPI
clock require 100 ohms differential routing; and programming USB D+/D- requires
90 ohms differential routing. This supersedes the older 85-ohm PCIe note. The
Hailo module datasheet provides no conflicting target and defers to the PCIe
M.2 specification. CM5 includes coupling capacitors on its PCIe transmitter,
and the M.2 module supplies its transmitter-side coupling; do not duplicate
them. Controlled impedance is set by stackup and trace geometry, not by adding
parallel termination resistors. The September/October 5 snapshots lacked differential-pair objects. The
October 9 audit confirms nine saved pairs and routed tracks; final rule scope,
impedance, and skew verification remain open (see the PCB audit).

## Historical PCB layout setup status — 2026-09-28

The board has a working outline of approximately 100 mm x 60 mm and a
four-layer stack: L1 `SIG 1`, L2 internal `GND`, L3 internal `PWR`, and L4
`SIG 2`. All 43 components are placed on the top side and inside the outline,
but placement does not close the open schematic corrections, footprint and
mechanical checks, or final clearance review. Routing has not begun.

The configured general rules are 0.15 mm clearance, 0.20 mm minimum and
0.25 mm preferred trace width, and 0.60 mm/0.30 mm through vias. The external
layout note reports a 1.0 mm maximum general width, while the current saved
PCB rule serializes a 0.50 mm maximum; reconcile this in Altium. Power nets
will require explicit current-based width/plane rules rather than relying on
the general signal-width rule.

The intended plane strategy is a continuous L2 ground plane and a continuous
L3 main-5-V plane. High-speed CSI, PCIe, and USB pairs should remain on L1 over
uninterrupted L2 ground where practical; avoid L4 for them because its adjacent
reference is the L3 power plane. The layout note reports that the main 5 V PCB
net was renamed to `5V` and assigned to L3, but the current saved PCB net table
still contains `NetC2_1` and the project documentation/schematic use
`5V_MAIN`/`5V_6.5A`. Re-open the PCB, verify and save both plane assignments,
then make the schematic and PCB rail name authoritative and ECO-stable.

Stackup-based 90-ohm and 100-ohm profiles were reported as calculated, but
the saved PCB still contains no differential-pair objects and retains the
generic 15 mil/10 mil differential routing rule. The reported CSI pair class
is not populated, and the routing rules are not connected to the profiles.
Finish and save the nine pair definitions/classes/rules before routing, then
verify the calculated widths/gaps against JLCPCB capability.

Route the MP2329, TPS54302, AP2112, their decoupling, and other critical power
loops first. Then route CSI/PCIe/USB and sensitive controls, ordinary signals,
power connections, ground stitching, and silkscreen. Mechanical-layer graphics
are reference/documentation geometry, not copper or silkscreen; Top Overlay is
actual silkscreen and must be checked against pads and component bodies. A
previous stale/corrupt footprint-instance DRC symptom appeared to clear after
replacing affected placed instances; final DRC must confirm it has not returned.

The first revision uses a simpler power-input design: the TPS25947 eFuse has
been removed because its added complexity is not appropriate for this first
board. The earlier eFuse selection and topology discussion remain in the
project history, but the eFuse is not part of the current schematic.

The first 100-pin CM5 connector now has its GPIO reference decision: pin 78
(`GPIO_VREF`) ties to the CM5's 3.3 V output pins 84 and 86, selecting 3.3 V
GPIO signaling. The Hailo-8L M.2 custom-symbol pinout is now also locked from
the Hailo module datasheet: all five 3.3 V contacts and nine grounds are used,
PCIe lane 0 connects to the CM5 with endpoint TX/RX crossed correctly, lane 1
is explicitly no-connect, and the reference-clock/reset/clock-request signals
are assigned. See `Research MD/PCIe-x1-Differential-Pairs-Explainer.md` for
the pin-by-pin table.

Rev A leaves `LED_nACT` (pin 21), `VBAT` (76), `PWR_BUT` (92), `LED_nPWR`
(95), and `PMIC_ENABLE` (99) unused; they receive no-connect markers.
`nRPIBOOT` (93) remains required for recovery. Optional status work may add
resistor-limited LEDs across `5V_MAIN`, `CM5_3.3V`, `3V3_HAILO`, and
`3V3_CAMERA`. Rail LEDs indicate voltage presence only; they do not prove
load capacity or every connector-pin connection.

The two local 3.3 V power branches are now selected. `5V_MAIN` from the
MP2329 feeds a dedicated **TPS54302DDCR** 3 A switching regulator (JLCPCB/LCSC
**C311983**) for `3V3_HAILO`; 5 V must not be applied directly to the Hailo
module. A separate `5V_MAIN` branch feeds an **AP2112K-3.3TRG1** 600 mA LDO
(JLCPCB/LCSC **C51118**) for `3V3_CAMERA`. The standard Raspberry Pi 22-pin
CSI connector requires only 3.3 V on pin 22; the camera module makes its lower
internal rails locally. The branches remain separate so Hailo load transients
and switching noise do not directly share the camera's 3.3 V rail.

The bring-up architecture is now defined. One USB-C connector is dedicated to
board power. A second USB-C connector is dedicated to CM5 programming and
recovery. The CM5's onboard eMMC is flashed through USB mass-storage mode; no
external SD-card socket is needed for the full CM5 variant. CM5 pin 93
(`nRPIBOOT`) is ECO-connected through an XUNPU `TS-1088R-02026`
(JLCPCB/LCSC **C455280**) normally-open momentary pushbutton to GND. A
labeled test point is still planned for USB recovery during power-up. The
switch was selected 2026-09-20,
replacing TE `3-1437565-0` / `C86463` for simpler two-terminal wiring.
**The switch is now placed and transferred:** the 2026-09-23 PCB ECO connects
`CN1-93` to `SW-1` and `SW-2` to GND. Footprint/datasheet validation,
accessible placement, a labeled test point, routing, and functional checks
remain open. The switch has a 3.9 x 2.93 mm body, 2 mm height, 2.6 N operating
force, 50 mA / 12 V rating, and Extended classification. Verify the exact
datasheet and land pattern before release. The CM5 provides the
10 kΩ pull-up to 3.3 V; no additional pull-up is planned.
The three-pin UART debug connector uses pin 55
(`GPIO14` / `UART0_TX`) and pin 51 (`GPIO15` / `UART0_RX`), plus ground, for
early-boot diagnostics. Wi-Fi and SSH are used for normal development after
Linux boots.

The carrier board does not require a separate microcontroller or bridge chip
for these functions. It routes the CM5 signals directly to the power circuit,
USB programming connector, UART header, camera, and Hailo PCIe interface.
See `Research MD/CM5-Connector-Wiring-and-Bringup.md` for the complete
signal-level map and staged bring-up plan.

Ethernet remains excluded from this revision. The CM5 already includes an
Ethernet PHY, but the project currently has no wired-network or PoE
requirement; adding the MagJack, protection, and four high-speed pairs would
increase board area and routing complexity without being necessary for the
Watchdog device.

## Daily changes and session log

A running summary, newest entry at the bottom. This lets you pick up where
the last work session left off without reading the whole file.

- **Session 1 (2026-07-22):** Picked the main parts — CM5 (4GB RAM, 32GB
  storage, WiFi built in), Hailo-8L AI chip on an M.2 slot (connects at PCIe
  Gen2 x1 speed, same setup Raspberry Pi's own AI Kit uses), a camera
  connector with its own control wires, a two-stage power system (main power
  chip → local regulators near each part), and a debug port (CM5 only,
  3 pins, 3.3V signal level). Confirmed CM5 over CM4 and a custom board over
  Raspberry Pi's AI HAT+ (reasons below under "Decisions locked"). Looked
  into pricing for the Hailo-8L (Raspberry Pi's AI Kit version is
  discontinued, third-party versions run $120-180, avoid international
  shipping forwarders). Next step: build the power budget spreadsheet
  (still not done), then order the CM5, Hailo-8L, and camera.
- **Session 2 (2026-07-25):** Redrew the "Main Compute Module" diagram
  (`Graphical/Carrier Board PCB.canvas`) as a left-to-right tree (board →
  root → CM5/Hailo-8L/Camera → their connector/power/signal-quality details),
  and turned each detail line into a checkbox. Then researched and picked
  connectors for all three parts (see "Hardware updates & discoveries"
  below). Also researched the power-input chain (power negotiation chip,
  protection chip, voltage converter, surge protector), the debug/control
  wiring, and the local regulators — and found that the Hailo-8L actually
  draws much more power than first assumed (6.6W / 2A, not "a few hundred
  mA"). Found three open questions: does the protection chip have enough
  voltage headroom, what part handles the Hailo-8L's power converter, and
  which exact camera model to buy. Next step: close those three questions,
  finish the power budget, then order parts.
- **Session 3 (2026-07-30):** Finished the power budget spreadsheet
  (closing a task from Session 1) — the real total power draw is **about
  13W with safety margin**, much lower than the ~20-23W first guessed. That
  old number came from a review of the CM5 running overclocked with a
  cooling fan, which doesn't apply here. Switched the power-negotiation chip
  (CH224K → CH224A, better voltage safety margin) and the main voltage
  converter (TPS54560 → MP2329GG-Z), and now request 9V from the charger
  instead of 20V since the corrected power number doesn't need it. Also
  double-checked the Hailo-8L's power needs directly in its datasheet
  (`Datasheets/4746521.pdf`, section 3.1): confirmed max draw is 6.6W/2A at
  full load, with typical use around 1.4-1.9W. This confirms a simple linear
  regulator (LDO) is not a good fit for that rail — it needs a real
  switching converter rated for at least 2A. Also cleaned up the project
  notes: deleted two files (`documentation.md`, `status.md`) that just
  repeated what's already in this file, and switched from separate
  per-session log files to one running `Journal.md`. Next step: pick the
  ≥2A converter for the Hailo-8L's power rail (oldest open item), pick the
  protection-chip part, and confirm the MP2329's resistor values against
  what's actually in stock.
- **Session 4 (2026-08-01):** Two planning decisions this session, no new
  parts picked. (1) **Timeline pushed back about 2.5 weeks** to add a
  professor review before ordering the board (class starts Sep 2, review +
  fixes budgeted about 2 weeks after that) — see "Timeline" below for exact
  dates. The internal work deadlines (schematic done Aug 9, layout done
  Aug 23) stay the same; the extra time is added *after* layout is done, not
  mixed into the design work itself. (2) **Changed the assembly plan**: the
  whole board — including connectors and other through-hole parts — will
  now be machine-assembled by JLCPCB, with no hand-soldering step. This
  fixes an earlier plan that was never really realistic: the 100-pin,
  very-fine-pitch CM5 connector was never something to hand-solder safely.
  **Superseded 2026-09-29:** the verified Amphenol CM5 connector is SMT with
  no hold-down holes; only the M.2 and USB-C connectors require any separate
  through-hole assembly consideration. Confirm whether those parts need a
  separate line item on the
  assembly quote. The USB-C connector was added to the schematic this
  session, but the exact part number isn't picked yet. Next step (same as
  before): pick the protection chip, pick the USB-C connector part, pick the
  Hailo-8L power converter, confirm the MP2329's resistor values are in
  stock.
- **Session 5 (2026-08-08):** Closed out the input-protection stage.
  **Picked all three parts:** TVS **SMBJ12A** (LCSC C151251), eFuse
  **TPS25947** (LCSC C3662799), backup fuse **1206T3A63V** (LCSC C354897,
  confirmed 18.4k in stock). Also **corrected the protection-stage
  topology** — the original order (TVS → fuse → eFuse) had a gap: a shunt
  TVS placed *before* the fuse means a TVS that fails shorted (a known TVS
  failure mode under an over-energy event) shorts VBUS straight to ground
  without the fuse ever seeing it. Reordered to **fuse → TVS → eFuse** (see
  "Input protection" below) so the fuse backs up both a shorted TVS and a
  shorted eFuse, not just the eFuse. This is a first-principles fix, not
  copied from a reference design yet — **still needs to be checked against
  the Spectre RM DevBoard's power-input section** before it's treated as
  final, consistent with this project's rule of never inventing protection
  topology from scratch. Next step: pick the USB-C connector part, pick the
  Hailo-8L power converter, confirm the MP2329's resistor values are in
  stock, then run the two planned LTspice simulations.
- **Session 6 (2026-08-08):** Checked whether any power-chain part
  qualifies for JLCPCB's Basic parts library (no per-part setup fee),
  since budget was raised as a concern. **None do** — CH224A, MP2329,
  USBLC6-2SC6, SMBJ12A, TPS25947, 1206T3A63V, AP2112K-3.3, TPS22965, and
  TPS22918 are all Extended (checked against JLCPCB's live parts database,
  not guessed). The only Basic-library TVS at all is SMBJ6.5CA, whose
  6.5V standoff is too low for our 9V rail — not usable. This isn't
  unusual: USB-PD/eFuse/voltage-specific protection parts essentially
  never make the Basic list. At $3/unique extended part (one-time per
  order, not per-unit), the 9 parts above run about $27 total — a fixed
  cost, not worth redesigning around. A stock-drop concern raised during
  this check (TPS25947, TPS22965) turned out to be a false alarm from a
  stale third-party mirror (jlcsearch.tscircuit.com) — LCSC's own live
  page shows TPS25947 at 1,461 units and TPS22965 at 317, both healthy.
  Lesson: check LCSC/JLCPCB directly for stock, not third-party mirrors.
- **Session 7 (2026-08-09):** Picked the USB-C connector part, closing the
  oldest open item in the power-input section. **TYPE-C-31-M-12** (HRO
  Electronics, LCSC **C165948**) — a 12-pin mid-mount USB-C receptacle,
  rated 5A/20V. Checked against the design's actual needs: CC1/CC2 present
  (required for CH224A's PD negotiation and cable-orientation detection),
  VBUS/GND spread across multiple pins, DP1/DN1 + DP2/DN2 for the USB 2.0
  debug/flashing line (mirrored pair, no SuperSpeed pins needed since no
  USB 3.0 is planned). At the fixed 9V request and ~13W budget, actual
  draw (~1.5A) sits well under the 5A rating, and 20V covers the 9V request
  with margin. SBU1/SBU2 are broken out but unused (alt-mode/audio only) —
  left no-connect. **Confirmed this part has through-hole mounting legs**
  (2× Ø0.50 mounting holes), not pure SMT — same open question as the DF40
  connector and M.2 socket on whether JLCPCB's assembly quote needs a
  separate through-hole line item (see "Outstanding" below). It's also a
  board-edge-mount part (datasheet calls out "PCB EDGE" against one side of
  the footprint) — normal for any USB-C receptacle, just needs the board
  outline to line up with it. Datasheet saved to
  `Datasheets/C165948.pdf`. Next step: footprint (Bill starting this now),
  then the Hailo-8L local converter (now the oldest unpicked part in the
  power chain).

- **Session 8 (2026-08-10):** Started the main power schematic from the
  selected USB-C connector. Locked the working names and topology:
  USB-C VBUS pins -> `USB_VBUS` -> fuse `F1` -> `FUSED_VBUS`; from
  `FUSED_VBUS`, the CH224A, TVS, and TPS25947 input branch in parallel,
  followed by the TPS25947 output -> MP2329 -> `5V_MAIN`. The CH224A is a
  controller on the VBUS node, not a series converter. For the CH224A, use
  the A/Q reference circuit, connect pin 1 `VHV` and pin 8 `VBUS` to the
  same `FUSED_VBUS` net, and use 6.8k ohms from CFG1 to ground for the 9V
  request. CFG2/CFG3 may float when I2C is not used; pins 4/5 DP/DM are
  no-connect if BC1.2 is not used, while CC1/CC2 (pins 7/6) remain connected
  to the USB-C connector. Confirmed the C165948 mapping: all VBUS contacts
  together, all GND contacts together, A6/B6 as USB D+, A7/B7 as USB D-,
  SBU1/SBU2 no-connect, and EH1-EH4 shell contacts to ground. Removed the
  copied Altium directory from the GitHub documentation repository; the
  authoritative Altium project is outside it at
  `C:\Users\Bill\Desktop\Bill's Folder\Altium\Project Watchdog`.

- **Session 9 (2026-08-16):** Defined the CM5 programming and boot plan. The
  board is programmed by flashing the CM5's onboard eMMC, not by programming a
  separate carrier-board microcontroller. The normal boot chain is CM5 ROM →
  EEPROM bootloader → eMMC → Linux → systemd → Watchdog services. The PCB
  needs an accessible USB 2.0 programming path, `nRPIBOOT` recovery control,
  a 3.3V debug UART, reset/power control, and status indicators. Added
  `Research MD/programming.md` with the full bring-up and recovery plan.
  The current power-rail datasheets from the local Obsidian project folder
  were copied into `Documentation/Datasheets`, including the current
  `TPS259470ARPWR` datasheet. Tomorrow: read the programming note, finish
  connecting the CH224A PD request node to the fuse, TVS, eFuse, and MP2329
  using the current local datasheets, and review the resulting schematic.
- **Session 10 (2026-09-08):** Locked the Hailo-8L M.2 custom-symbol pinout
  from the Hailo Rev. 4.0 module datasheet and mapped PCIe lane 0, reference
  clock, reset, and clock request to the current CM5 pins. Lane 1 and all
  Hailo-unused contacts are explicit no-connects; configuration contacts are
  reserved for optional module detection. Recorded that `5V_MAIN` still
  needs two separate local power branches: a ≥2 A 3.3 V switching rail for
  the M.2 socket and a camera regulator feeding the CSI-2 connector after its
  voltage/pinout is verified. No Altium binary was changed and nothing was
  pushed. The component-selection and CSI-voltage portions of this checkpoint
  were superseded by Session 11; CAD wiring and sequencing remain open.
- **Session 11 (2026-09-08):** Closed the two local 3.3 V power-rail choices.
  The Hailo M.2 branch uses TI **TPS54302DDCR**, JLCPCB/LCSC **C311983**, a
  3 A synchronous adjustable buck configured for 3.3 V. The camera branch
  remains separate and uses Diodes Incorporated **AP2112K-3.3TRG1**,
  JLCPCB/LCSC **C51118**, a fixed 3.3 V/600 mA LDO. Confirmed the Raspberry Pi
  22-pin CSI connector takes 3.3 V on pin 22 and does not require a carrier
  1.8 V input. Stock checked during selection: C51118 had 64,064 units at
  JLCPCB and C311983 had healthy distributor stock. No commit or push was
  requested.
- **Session 12 (2026-09-09):** Normalized the M.2 and local-power information
  across the project documentation. The PCIe explainer is the detailed
  technical reference for the Hailo socket pin map; the power-design explainer
  is the detailed technical reference for the `5V_MAIN` → `3V3_HAILO` and `3V3_CAMERA`
  branches; this file and `Journal.md` retain the concise status/history.
  Updated the design audit to show the Hailo regulator selection as resolved
  while keeping CAD implementation, power verification, and reset sequencing
  open. Documentation changes are local only; nothing was pushed.
- **Session 13 (2026-09-18 to 2026-09-19):** Completed and sourced the
  TPS54302 Hailo buck passives and recorded the intended AP2112 camera LDO,
  whose completion claim was later superseded by the U3 saved-CAD findings. Consolidated
  the CM5 and M.2/CSI schematic sheets, and wired the M.2 PCIe and full 22-pin
  CSI interfaces to the CM5. Corrected misleading CM5 MIPI display labels and
  locked the authoritative pin map. Changes were committed and pushed through
  commit `4f6d2bf`; PCB differential routing and remaining base-interface/ERC
  work are the next phase.
- **Session 14 (2026-09-28):** Established the approximately 100 mm x 60 mm
  working outline, placed all 43 components, and configured the four-layer
  `SIG 1`/`GND`/`PWR`/`SIG 2` stack plus basic clearance, width, and via rules.
  The layout note reports continuous L2 ground and L3 5 V planes and completed
  impedance calculations, but differential-pair objects/class membership and
  profile-linked routing rules remain unfinished. Raw saved-PCB review also
  found the main rail still serialized as `NetC2_1`, no pair objects, the
  generic differential rule, and a 0.50 mm rather than reported 1.0 mm general
  maximum width. Verify/save those items in Altium. Routing starts with power
  converter and decoupling loops, then the nine high-speed pairs.

### 2026-10-09 - Saved PCB routing audit

Independently inspected the October 8 saved PCB. Nine differential pairs and
substantial copper routing are present. Updated the immediate work to corner
GND vias, outline revisions, polygon pours, connectivity cleanup, differential
rule/USB skew review, and final DRC. Evidence and inspection limits are recorded
in [the audit](PCB-Audit-2026-10-09.md). No CAD changes or DRC execution occurred.

### 2026-10-14 — Design checks complete; sourcing and manufacturing files remain

Bill reports routing, DRC, polygon pour, electrical testing, high-speed,
mechanical, and power verification complete. Updated the current checklist to
leave only final component sourcing and fabrication/assembly file preparation.
Preserved older audit findings as superseded history. No CAD edits or output
generation were performed; documentation-only work was requested.

## Project summary

Summer 2026 goal: design a custom **CM5 carrier board in Altium** (PCB
design software) that turns the Watchdog device into a **standalone smart
camera** — CM5 computer + Hailo-8L AI chip + camera, all on one custom
4-layer circuit board. The AI processing moves onto the device itself; the
old setup (PC server + video streaming pipeline) goes away. The alarm system
stays the same: detection → WiFi message → ESP32 gateway → radio signal →
alarm unit.

Why the deadline matters: **fall new-grad job recruiting.** The board needs
to be built, working, and documented as a finished portfolio piece in time
for that.

> **Timeline note (2026-08-01):** the target finish date has slipped from
> "late September" to a more realistic **mid-to-late October**, because of
> the Session 4 decision to add a professor review before ordering the
> board, plus normal manufacturing and part-sourcing time. This is a
> deliberate tradeoff (a correct board matters more than the calendar date),
> but it's worth double-checking that mid-October still works for the
> recruiting timeline. Full breakdown under "Timeline" below.

The design approach was checked twice against "is this just reinventing the
Raspberry Pi AI HAT+" and against a full rethink from scratch (see
"Decisions locked" and "Architecture reasoning" below) — both times the
answer was to keep building the custom board. The AI HAT+ only solves the
AI-chip connector problem and still needs a full separate Raspberry Pi 5
underneath it. Custom CM5 boards are also still rare (the CM5 only came out
in late 2024), unlike the older, well-documented CM4.

## Locked components

- **CM5**: 4GB RAM, 32GB built-in storage, WiFi. (A 2GB version was
  considered when 4GB prices spiked due to a shortage — the real price
  difference between 2GB and 4GB is only about $25; resellers were just
  marking up the sold-out 4GB version by over $100. The 4GB version avoids
  running out of memory during heavy tasks like compiling OpenCV from
  source code — the 2GB version would work for normal use but was riskier
  for development.)
- **Hailo-8L**, an AI chip rated at 13 TOPS (trillion operations per
  second — a measure of AI processing speed), on an M.2 B+M connector
  (2242 size), rated for PCIe Gen3 x2 (a faster connection standard than
  what we'll actually use).
  - Raspberry Pi no longer sells this chip by itself (their AI Kit is
    discontinued, and they've said they won't sell the Hailo-8L without
    their own HAT board). Buy it from third-party sellers (Waveshare,
    Yahboom on Amazon) instead, or use the Hailo-8 (a similar but
    higher-performance chip, 26 TOPS, similar price) if the 8L isn't
    available. Avoid international shipping-forwarder websites — one $99
    part quoted came out to $154 after forwarder shipping fees.
  - **The CM5 only exposes a PCIe Gen2 x1 connection** externally (its
    internal chip can technically go faster, but Raspberry Pi limits the
    external connector to Gen2 for signal-quality reasons). The Hailo-8L
    will automatically negotiate down to this slower connection — this is
    completely normal and is the exact same setup Raspberry Pi's own AI Kit
    uses (Pi 5 + Hailo-8L), which is proven to work. This only reduces data
    transfer speed, not the chip's actual AI processing power (13 TOPS
    stays the same). The data going back and forth (detection boxes and
    labels, not raw video) is small enough that the slower connection is
    still plenty fast.
  - The board uses a 67-contact M-key socket that accepts the Hailo-8L's
    B+M-key edge. The socket exposes both Hailo PCIe lane sets, but only one
    set (lane 0) is wired because the CM5 exposes only x1; lane 1 is left
    unconnected.
- **Camera**: connects over CSI-2 (a 4-wire-pair video interface, plus a
  clock wire, wire lengths need to be closely matched) to the CM5. Also
  needs a **separate 2-wire control connection (I2C)** for camera settings
  (exposure, gain, resolution) — easy to miss since it's separate from the
  video wires. The selected camera is the standard Raspberry Pi Camera Module
  3 using the IMX708 sensor, not the Wide variant. The official
  [CM5 datasheet](https://datasheets.raspberrypi.com/cm5/cm5-datasheet.pdf) specifies
  internal **1.8 kΩ pull-ups to `CM5_3.3V`** on `SCL0` and `SDA0`, so the
  carrier does not add another pull-up pair by default.

## Decisions locked

- **A custom carrier board, not a HAT (add-on board), not a full computer
  board.** The CM5 handles the hardest parts (the dense chip packaging,
  memory, WiFi certification); everything else is built around it.
- **CM5 over CM4** (re-confirmed). They use the same connector family but
  **different pin arrangements (~23 pins differ)** — so none of the
  connector wiring work carries over between them. The CM4 is also slower
  (CPU, RAM, storage) and has no USB 3.0, with the same PCIe speed limit as
  the CM5 anyway — so switching would give up performance for no real
  benefit. CM4 boards are also extremely common already (lots of tutorials
  and off-the-shelf kits), while CM5 boards are still rare, which works
  against the goal of building something that isn't already a solved
  problem.
- **Altium** (the PCB design software, available through an NYU license).
  Existing reference designs (in KiCad, a different tool) get imported just
  to study, not copied directly.
- **4 layers**, JLCPCB's controlled-impedance stackup (a specific
  layer/material setup that keeps signal quality consistent), **full
  JLCPCB machine assembly for every part — including connectors and other
  through-hole parts** (changed 2026-08-01; no hand-soldering planned at
  all). This replaces the earlier plan below, which wasn't realistic anyway
  for a connector with 100 tiny 0.4mm-spaced pins.
  **Still open:** confirm with JLCPCB whether the M.2 socket and USB-C
  connector's through-hole features need a separate line item from regular
  surface-mount assembly. The verified Amphenol CM5 connector is SMT and does
  not belong in this through-hole check.
  <br>*(Replaced 2026-08-01, kept here for history: the old plan was
  "machine-assemble the small surface-mount parts; hand-solder the
  connectors and through-hole parts.")*
- **No screen output.** No HDMI port (cut to reduce design complexity —
  two fewer sets of matched wire pairs to route). Remote login over WiFi is
  the main way to use the board (free — WiFi is already built into the CM5).
  The debug port is the required backup for troubleshooting boot problems.
- **No Ethernet port, no extra USB ports, no audio.**
- **Power-over-Ethernet cut**, pushed to a future revision (that revision
  would replace the power-input section but keep the voltage converter).
- **Battery ruled out** — a 15-25W continuous power draw would drain any
  reasonable battery pack in a few hours. The device stays plugged into the
  wall, full stop.
- **Power input: USB-C with Power Delivery (a standard that lets a device
  ask a charger for a specific voltage).** The negotiation chip (**CH224A**,
  LCSC part C42459160, confirmed in stock — set by resistor values on its
  control pins, no software needed, works with PD3.0/2.0 and Quick Charge)
  requests **9V** (not 20V — the corrected power number doesn't need the
  higher voltage), set with a single 6.8k-ohm resistor. Chose CH224A over
  CH224K because CH224A's power-input pins can handle up to 32V versus
  CH224K's 13.5V, giving more safety margin for the protection stage. Two
  extra pins (CFG2/CFG3) are reserved for a possible CM5 control-bus
  connection and may float in the fixed-resistor configuration. The software
  can check which voltage actually got negotiated and monitor live current
  during testing — this comes essentially for free with the resistor-based
  setup. The VBUS pin must be connected directly to the VHV pin per the
  reference design (easy to forget when drawing the schematic). No special
  "e-marker" chip needed since we're well under the 20V/60W threshold that
  requires one. The CH224A only negotiates and passes voltage through
  unchanged — it doesn't convert or regulate voltage itself; its "power
  good" pin just reports whether negotiation succeeded. The board refuses
  to run on plain 5V-only chargers (avoids weird brownout bugs). Backup
  plan if this gets complicated: switch to a plain USB-C connector with a
  standard 5.1V/5A charger, no negotiation.
  **USB-C connector: TYPE-C-31-M-12** (HRO Electronics, LCSC **C165948**),
  picked 2026-08-09 (Session 7) — 12-pin mid-mount receptacle, 5A/20V,
  CC1/CC2 for PD, USB 2.0 data pairs (DP1/DN1, DP2/DN2, no SuperSpeed
  needed). Through-hole mounting legs, board-edge-mount footprint. See
  Session 7 note above for the full reasoning.
  Voltage converter: **MP2329GG-Z** (from MPS, LCSC part C5349327,
  confirmed in stock) — accepts 4.5-24V in, outputs an adjustable 0.6-13V,
  rated for 6.5A continuous / 7.5A peak, small QFN-11 package. This is the
  only part in the chain that actually converts power — it steps the
  negotiated 9V down to the 5V/5A main power rail (the "backbone" that
  feeds everything else). The 6.5A rating is a ceiling; actual draw is
  around 2.6A given the corrected ~13W budget — well under half its
  capacity. The 5V-output resistor values (from the datasheet): R1 =
  40.2k ohms, R2 = 5.49k ohms, C4 = 33pF, inductor = 3.3µH — still need to
  confirm these exact parts are currently in stock (open item).
- **Input protection — simplified for the first revision (2026-09-07).**
  The TPS25947 eFuse has been removed from the schematic because it adds
  complexity that is not justified for this first board. The earlier eFuse
  choice and fuse → TVS → eFuse topology are historical decisions, not the
  current implementation. Retain and document only the protection parts that
  remain in the schematic after the simplified power path is finalized.
- **Handling weak chargers:** the negotiation chip's status output lights
  an LED at minimum (so you can see if a weak charger is connected);
  optionally also wired to a CM5 input pin so software can check the
  wattage. No automatic power-limiting based on this in the first version.
- **CM5 version: with built-in storage** (flashed once over USB using a
  jumper wire trick called nRPIBOOT). Decided against the microSD-card
  version — that would add a connector and a removable part that could fail,
  for a device that's supposed to be a sealed, finished unit. The small cost
  savings weren't worth it this late in the schedule.

## Power architecture

Power budget (corrected 2026-07-30 — replaces the earlier ~20-23W estimate,
which came from a review of the CM5 running overclocked with active cooling,
which doesn't apply to this project):

| Component | Power |
|---|---|
| CM5 (normal speed, typical concurrent workload) | ~7.5W |
| Hailo-8L (running AI detection) | ~2.5W |
| Camera (IMX708 sensor) | <1W |
| Other stuff (status LEDs, backup clock chip) | ~0.5W |
| **Raw total** | **~11.5W** |
| **With 15% safety margin** | **~13W** |

Note: the ~2.5W Hailo-8L number above is a rough estimate for typical use,
not from the datasheet — the actual datasheet (`Datasheets/4746521.pdf`,
section 3.1) lists the max power draw as **6.6W/2A at full load**, with
typical benchmark tests around 1.4-1.9W. The local voltage regulator for
that chip's power rail has to be sized for the 6.6W/2A worst case, not the
rough typical-use estimate — see below.

Even a basic 5V/3A USB-C connection (no negotiation needed, 15W total) would
almost cover the ~13W total, but the safety margin would be thin (~2W),
which is why we're keeping the smarter negotiation setup instead of
dropping it for simplicity.

```
USB-C power in ──→ CH224A (asks for 9V, passes it straight through — no conversion)
               ──→ simplified input-protection path (no TPS25947 eFuse)
               ──→ MP2329 voltage converter (drops 9V to 5V; current rises to match load, ~95% efficient)
               ──→ 5V/5A main power rail (a shared bus, not a fixed split)
                    ├──→ CM5 (uses 5V directly; its own internal power chip handles further conversion)
                    ├──→ TPS54302 buck (5V→3.3V, 3A) → Hailo-8L M.2 slot
                    └──→ AP2112K-3.3 LDO (5V→3.3V, 600mA) → CSI pin 22
```

Voltage and current trade off against each other at roughly constant power
through the converter stage (power = volts × amps, at ~90-95% efficiency) —
requesting a higher voltage from the charger doesn't change how much total
power the board actually uses. It just changes the voltage/current split of
delivering that same power through a USB-C cable, which usually has a
current limit of about 3A unless it's a special higher-rated cable.

Two stages: negotiation chip → one shared 5V/5A power rail → separate local
regulators at each part that needs a different voltage. This is a standard,
proven pattern, chosen instead of trying to generate every needed voltage
straight off the main converter:

- The CM5 uses 5V directly through its connector (its own internal power
  chip handles further conversion to whatever its processor/memory need —
  that's not something we have to design).
- M.2 slot: a local 3.3V regulator near the Hailo-8L connector. **Confirmed
  the Hailo-8L can draw up to 6.6W / 2A at 3.3V (1.5W typical)** — from the
  chip's own datasheet (`Datasheets/4746521.pdf`), much higher than the
  "few hundred mA" first assumed. This rules out a simple linear regulator
  here (it would waste about 3.4W as heat at max load). The selected part is
  TI **TPS54302DDCR** (JLCPCB/LCSC **C311983**), a 4.5V-to-28V-input, 3A,
  400kHz synchronous adjustable buck in TSOT-23-6. Configure it for 3.3V
  with 100kΩ from output to FB, 22.1kΩ from FB to ground, 47pF across the
  upper resistor, a 6.8µH inductor, at least 10µF ceramic input decoupling,
  0.1µF from BOOT to SW, and 44µF effective ceramic output capacitance as
  the TI datasheet starting point. The inductor must be rated for at least
  3A RMS and preferably more than 4A saturation. The converter has no
  power-good output, so PCIe reset sequencing remains a separate requirement.
- Camera: the standard Raspberry Pi 22-pin CSI connector accepts one 3.3V
  supply on pin 22. It does not need a separate 1.8V carrier rail; Raspberry
  Pi Camera Module 3 makes its 2.8V, 1.8V, and 1.1V rails on the camera PCB.
  The dedicated camera regulator is Diodes Incorporated
  **AP2112K-3.3TRG1** (JLCPCB/LCSC **C51118**), a fixed 3.3V, 600mA LDO in
  SOT-25-5. The intended circuit uses two `C15849` 1µF/50V/X5R/0603
  capacitors: one directly from VIN to ground and one directly from VOUT to
  ground. The saved `U3` implementation is not correct: pins 2–5 are
  misassigned and the output capacitor is missing. The intended connections
  are VIN and EN to `5V_MAIN`, NC open, and VOUT to `3V3_CAMERA`. The selected
  standard Raspberry Pi Camera Module 3 current requirement still needs a
  final documented check; 300mA remains a thermal review case. At that load the LDO
  dissipates roughly 0.51W from a 5V input and has an estimated 94°C junction
  rise using the datasheet's 184°C/W figure, so give it useful copper area and
  verify temperature on the prototype.

Why use local regulators instead of one big one: shorter wire runs to each
part (less voltage loss, cleaner power), each rail can be tested/tuned on
its own, and a problem on one rail doesn't take down the whole board. More
importantly here, the Hailo-8L has large, fast load changes. Keeping its
switching 3.3V rail separate prevents those transients and most of that rail's
noise from being applied directly to the camera supply. Both branches still
share `5V_MAIN` and ground, so layout and local decoupling remain important.

Also still needs to be figured out:
- **Power-up sequencing** (a delay circuit or a switch chip on each power
  rail) — for example, the 3.3V rail on the M.2 slot needs to be stable
  *before* the reset signal to the Hailo-8L is released.
- **Per-rail power switches**, specifically to support the planned bring-up
  process: power on one section at a time (empty board → CM5 installed →
  debug console working → the rest of the parts), checking each step before
  turning on anything expensive. Confirmed candidates: **TPS22965** (6A,
  LCSC C347592) for the M.2/Hailo-8L rail, **TPS22918** (2A, LCSC C131941)
  for the smaller camera rail.

## Debug / bring-up

- **The debug port only works with the CM5.** Neither the Hailo-8L nor the
  camera produces any boot-up messages of its own — the Hailo-8L is
  controlled over PCIe by software (HailoRT) running on the CM5, and it has
  no operating system of its own; the camera is a simple sensor with
  nothing to report. This one debug port, wired straight to the CM5's
  connector pins, is the only way to see what's happening on the board.
- Header: a plain 3-pin (transmit, receive, ground) 2.54mm-spacing
  through-hole pin header (a basic, common part, LCSC/JLCPCB part C49257).
  Connect an external USB-to-serial adapter, and it **must be set to 3.3V
  logic level, not 5V** — 5V will damage the pins. Common adapter chips
  (CP2102 or FT232RL) usually have a 3.3V/5V switch — **several ship with
  the switch defaulted to 5V, so always check the switch position before
  the first connection**, don't just trust the printed label. Connect the
  adapter's transmit wire to the board's receive pin and vice versa (this
  is the standard, required wiring for this kind of connection). Terminal
  settings: 115200 baud rate, 8 data bits, no parity, 1 stop bit — use
  PuTTY on Windows, or `screen`/`minicom` on Git Bash/WSL (Linux-style
  terminal tools).
- This only lets you *watch* what's happening — it can't be used to flash
  new software. Flashing the CM5's built-in storage uses a separate method
  (USB port + the nRPIBOOT jumper wire, already covered above).

## How each part gets "programmed" (the mental model)

- **CM5**: has real permanent storage built in, gets flashed once over USB
  using the nRPIBOOT jumper. After that, it boots its own operating system
  on its own like a normal computer.
- **Hailo-8L**: has no permanent storage and no operating system. An AI
  model (for example YOLOv8n, an object-detection model) gets converted on
  a separate computer using Hailo's compiler tool into a `.hef` file, which
  gets copied onto the CM5 like any normal file, and then loaded onto the
  Hailo-8L chip over the PCIe connection every time the board powers on.
  Nothing stays saved on the chip itself between power cycles — this is
  completely normal for this type of AI/graphics accelerator chip.
- **Camera**: no storage, nothing to flash. The CM5 sets it up live over the
  control wires every time it starts (exposure, resolution, video format),
  and the video data streams over the CSI connection in real time.

## Physics notes agreed on

- Voltage converters trade voltage for current at (roughly) constant total
  power. A "buck" converter steps voltage down and current up; a "boost"
  converter does the opposite. **Total watts out can never be more than
  watts in — always.** A weak charger can't be forced to output more power
  than it's actually able to supply.
- With Power Delivery, the *charger* does any voltage boosting on its side
  of the cable — the board itself only ever steps voltage **down**. One
  conversion stage, one direction.

## Simulation plan (added 2026-08-01)

LTspice (a circuit simulation tool) only covers analog power behavior —
voltage, current, ripple, loop stability, and how the circuit responds to
sudden changes in load. It does **not** cover PCIe or CSI-2 signal
quality — that's a separate, later step done in Altium after the board
layout exists.

Only two simulations are planned, not a simulation of every part:

- **Skip:** the CH224A (it's just resistor-set pass-through, nothing
  changes over time to simulate), the camera's linear regulator (a simple,
  well-understood part), and the sequencing delay circuit (simple math from
  the datasheet is enough).
- **Simulate: the MP2329 converter (9V→5V main rail).** The highest-value
  simulation — it closes an open question (confirming the resistor values
  actually produce exactly 5.0V), checks that the circuit stays stable, and
  tests how the rail responds to a sudden jump in load (from the CM5 idling
  to the Hailo-8L at full power, roughly 1.5W→6.6W almost instantly) to
  check the voltage doesn't dip low enough to cause a brownout. Use MPS's
  own simulation model for this part, not a generic stand-in.
- **Simulate: the Hailo-8L's local converter**, once it's picked — same
  kind of test, same reasoning. The candidate parts (TI/MPS brands) publish
  their own simulation models too.

Plan: finish picking the protection chip and the Hailo-8L's converter
*before* running either simulation, so both simulations happen back-to-back
with the real parts' models instead of simulating once now and having to
redo it later with different parts.

## Historical subsystem risk list — release checks superseded on 2026-10-14

- 🔴 **Power system** — highest risk (a bad power design causes bugs that
  look like software problems), but also Bill's strongest area (from LED
  driver design experience). Budget for the worst case first.
- ✅ **CM5 connector pair — component verification closed.** `CN1` and `CN2`
  are the exact Amphenol `10164227-1001A1RLF` parts specified for CM5. Their
  100-pin symbols, physical pad numbering, footprint association, and 0.40 mm
  land pattern match the manufacturer drawing. They do not need replacement
  or library modification and are ready to route. Retain the planned 1:1 fit
  check with a real CM5 as final board-level confirmation of connector
  placement, module orientation, and surrounding clearances.
- 🟡 **PCIe connection to the M.2 slot** — the trickiest new skill on this
  project. Full wire list: 2 pairs for data (transmit and receive), 1 pair
  for the shared clock, plus 2 single control wires, plus power/ground (8
  signal wires total). Plan: set up the board's layer stack and design
  rules *first*, then route the wires. Usually fails "soft" (falls back to
  the slower expected speed) rather than failing completely.
- 🟡 **Camera connection (CSI-2)** — 4 data wire pairs plus a clock pair,
  lengths closely matched, plus the separate 2-wire control connection.
  Same care needed as the PCIe wiring above.
- 🟢 **USB 2.0 + flashing port** — one easy-to-route wire pair plus the
  nRPIBOOT jumper. Copy the reference design directly.
- 🟢 **Basic extras** — debug port, per-rail status LEDs, backup clock chip
  + coin-cell battery, fan connector (speed-control wire + transistor).
  Cheap and useful for testing, but the first things cut if the schedule
  gets tight: backup clock chip and fan.

## Reference designs on hand

- **CM5 IO Board** (official Raspberry Pi reference design, in KiCad —
  imported into Altium for study): the authoritative technical reference for the connector
  pin layout, power sequencing, and protection design. Never invent a pin
  mapping — always copy this one.
- **Raspberry Pi M.2 HAT+** (official, published schematic): a good worked
  example of the M.2 slot wiring on its own, including the 3.3V setup and
  how a single-lane connection can plug into a wider-spec M.2 socket (same
  situation as our Hailo-8L link speed).
- **Spectre RM DevBoard** (belongs to the project's outside reviewer, not
  Bill's design — a different chip, 6 layers): worth studying for its power
  input section (higher voltage input, surge protection, two converters)
  and its standard 6-layer layer stack. The reviewer looks over the layout
  in week 5.5 (see "Timeline" below for updated dates).
- **Raspberry Pi AI HAT+ / AI Kit**: uses the same family of AI chip, useful
  specifically as a reference for the PCIe-to-Hailo wiring, but NOT a
  template for the rest of the board — it only solves the AI-chip connector
  problem, needs a full separate Raspberry Pi 5 underneath it for power and
  everything else, and solders the AI chip permanently instead of using a
  removable slot like this project does.

## Historical timeline — not the current release checklist

**Revised 2026-08-01 (Session 4).** The internal work deadlines are
unchanged from the original plan below — schematic finished by Aug 9,
layout finished by Aug 23. What's new is a **professor review step added
between "layout finished" and "order the board"**: class starts Sep 2,
review + any fixes budgeted about 2 weeks after that, pushing the board
order to **around Sep 16** (was Aug 29-31). This is a deliberate tradeoff —
spending extra calendar time to reduce the risk of ordering a wrong board,
on an expensive, fully-machine-assembled design — not slower design work.
The original internal deadlines should **not** relax just because there's
more time downstream.

Result: bare circuit board back around Sep 23-25, assembled board back
around Sep 30-Oct 6 (parts sourcing adds lead time), then testing/bring-up
after that. Realistic finished, working board: **mid-to-late October**, not
the original "late September" target (see the note under Project Summary
above) — this is a real, unresolved tension against the recruiting
deadline, worth revisiting.

Original 6-week plan (the dates below are the internal work deadlines;
everything from the board order onward is replaced by the paragraph above):

- **Week 1 (Jul 20-26):** Block diagram + power budget spreadsheet. Study
  the CM5 datasheet and reference board schematic. Pick key parts (power
  chip, converter, protection chip, connectors). **Order the CM5, Hailo-8L,
  and camera now** (they take time to ship). ✅ Done — all three ordered
  and in transit as of Session 4, the one deadline in this plan that didn't
  depend on schematic progress.
- **Weeks 2-3 (Jul 27-Aug 9):** Full schematic. Order: power section →
  main connectors → PCIe/M.2 → camera → USB → extras. Use only verified,
  checked connector footprints.
  Deadline: schematic review done by Aug 9, or cut the backup clock chip
  and fan to stay on schedule.
- **Weeks 3-5 (Aug 10-23):** Layout. Order: layer stack + design rules →
  connector/module placement → power section → high-speed wiring → the
  rest. Do the 1:1 paper fit-check here.
- **Professor review window (Sep 2 → ~Sep 16):** New in Session 4. Hand off
  the design (finished wiring, clean design-rule check, a short list of
  what to focus on — the connector wiring and power system are the top
  priorities) to the reviewer, then apply any fixes.
- **~Sep 16:** Order the board — design files, boards, stencil, and full
  assembly (surface-mount + through-hole).
- **~Sep 23-25:** Bare circuit board arrives from JLCPCB (standard turn
  time).
- **~Sep 30-Oct 6:** Assembled board arrives (parts sourcing adds lead
  time).
- **Bring-up (right after assembly arrives):** power on one section at a
  time — empty board → CM5 installed → debug console working → rest of the
  parts. The software side is already proven to work, so any problem found
  here is a hardware issue, not a software one.
- **Parallel work (any weekend, ongoing):** run the Hailo-8L on the
  existing Raspberry Pi 5 (using a PCIe adapter cable) — compile YOLOv8n,
  connect it to the existing WiFi→ESP32 alarm path, measure real
  frames-per-second. This proves out the software side separately from the
  hardware, so bring-up in October only has to debug hardware.

## Outstanding / carried over

For this PCB release, only final component sourcing and the fabrication/assembly
file package remain. Use the current checklist at the top of this document.
The earlier electrical, high-speed, mechanical, power, routing, DRC, and pour
checks are closed by Bill's 2026-10-14 completion report.

<details>
<summary>Historical carried-over notes and separate software/project tasks</summary>

The list below is preserved as a historical snapshot. Its PCB verification
items are superseded by the current completion report. Separate software,
security, and general-project tasks have not been newly assessed or closed.

- **Change the WiFi router password** — has been open since May, back when
  the code repository was public.
- `wireless_detection_rpi.py` (old detection script) is broken — doesn't
  matter if the move to a standalone board goes through, since the
  Raspberry Pi 5 + Hailo test setup replaces it anyway.
- Whether to have different alarm behavior per animal type — still
  undecided, doesn't affect the carrier board work.
- `protocol.md` (a doc describing the radio protocol) — still needs to be
  written up from the existing firmware code (codes: 11111 = dog, 22222 =
  cat, 12345 = default; pulse length 350; 24-bit code; sent 10 times; UDP
  port 5005; message format `DETECTED:<classname>`).
- Buy the Hailo-8L (or Hailo-8 as backup) — pricing/availability was
  unsettled. **Update: ordered as of Session 4** (see the checkmark under
  Timeline, Week 1) — keeping this line for history, can be deleted next
  cleanup.
- **Hailo converter is resolved:** TPS54302DDCR (`C311983`) with the final
  documented passives supplies `3V3_HAILO`; do not reopen converter selection
  unless testing exposes a real problem.
- **Camera selection is resolved:** use the standard Raspberry Pi Camera
  Module 3 with the IMX708 sensor, not Camera Module 3 Wide. It is powered
  from `3V3_CAMERA`; U3 correction, load/thermal verification, cable
  orientation, and layout verification remain open.
- **Finish documenting the simplified input-protection path** — the TPS25947
  eFuse is removed for this first revision. Confirm the remaining protection
  parts and final schematic topology; the earlier fuse → TVS → eFuse review
  is no longer applicable.
- **M.2 and CSI interfaces are drawn.** Remaining CM5 work is base
  power/ground/no-connect treatment, programming USB, UART, recovery controls,
  and whole-project compile/ERC verification.
- **Hailo reset timing remains open.** Rev A omits TPS22965/TPS22918 and uses
  always-on local rails; verify that CM5 `PCIe_nRST` remains asserted until
  `3V3_HAILO` is stable, and add circuitry only if that check fails.
- **Confirm the MP2329's resistor values** (R1 = 40.2k ohms, R2 = 5.49k
  ohms, C4 = 33pF, inductor = 3.3µH, from the datasheet) are actually
  available in current stock.
- **USB-C connector part picked (Session 7)** — TYPE-C-31-M-12, LCSC
  C165948. Confirmed it has through-hole mounting legs, same as flagged
  below. Footprint in progress.
- **Confirm JLCPCB's through-hole assembly terms** — new as of Session 4,
  now covers the M.2 socket and USB-C connector (C165948, confirmed
  through-hole legs as of Session 7). The verified Amphenol CM5 connector is
  SMT with no hold-down holes and is excluded from this check. Does
  the switch to full machine assembly (no hand-soldering) need a separate
  quote line for these versus regular surface-mount assembly? Not yet
  checked against JLCPCB's assembly options.

</details>

## Working style (for future sessions)

- Big picture before small details — Bill will say "slow down" if needed;
  respect that.
- Step-by-step, explain before acting. Direct tone, real opinions welcome.
- Keep the software and hardware work separate so problems can be isolated
  (prove the software works on the Raspberry Pi 5 before the custom board
  even exists).
- When a scope-change or pivot idea comes up (like "skip on-device AI and
  stream to a server instead," "switch to CM4," "is this project just an
  existing product") — give a direct opinion on the tradeoff before doing
  anything. Bill wants pushback if something would undo earlier decisions
  or hurt the recruiting deadline, not silent agreement.
- **Push documentation to GitHub at the end of every work session, not
  "eventually."** Added 2026-08-01 after finding CLAUDE.md and Journal.md
  were 6 days out of date mid-planning-session — an outdated Journal entry
  leads to bad timeline/status decisions. Note: the GitHub connection in
  claude.ai is read-only — it can only read from GitHub into a
  conversation, not push changes back. Actual pushes have to happen through
  Claude Code, plain git commands, or editing directly on GitHub.com.

---

## Obsidian vault — what to build here

This folder is an Obsidian vault (a note-taking app) used to **visually
map** the carrier board project as it develops. This is a planning/notes
tool, not the actual code repository — don't touch PCB design files,
firmware code, or the real git repo from here.

### Working style for this vault specifically

- **Bill does the planning. The assistant's job is to build exactly what's
  asked, then get double-checked** — don't add extra scope, layers,
  colors, groupings, or "helpful" extras unless specifically asked for.
  Default to the smallest version of any request. If a request is at all
  unclear, confirm in plain language before creating a `.canvas` (diagram)
  file.
- Use `.canvas` files for anything spatial/relational (diagrams). Use plain
  `.md` notes for anything that's just text/reference.

### Current task: Main Compute Module map

- One root box: **Main Compute Module**
- Three child boxes: **CM5**, **Hailo-8L**, **Camera**
- Three arrows: root → each child
- No colors, no groups, no layers, no summary text block — explicitly
  ruled out as too much for this pass. Each child box is where more detail
  gets added in future, separate requests — don't build that structure in
  advance.

### Hardware updates & discoveries

A running log of concrete facts and decisions found during research — this
is the "what we learned and when" record, separate from the summary above.
Update this section (or split it into its own note, e.g.
`Timeline/Hardware-Log.md`) as new sourcing or spec findings come up:

- **Hailo-8L no longer sold by itself by Raspberry Pi** — their AI Kit is
  discontinued, and they've confirmed no plans to sell the chip without
  their own HAT board. Third-party sellers (Waveshare, Yahboom) are the
  path forward now.
- **The CM5's external PCIe connection is Gen2 x1, not Gen3 x2** — the
  chip inside can technically go faster, but Raspberry Pi only certifies
  the slower speed for the external connector, for signal-quality reasons.
  Confirmed this is fine for the Hailo-8L: it automatically drops to the
  slower speed, identical to how Raspberry Pi's own AI Kit works (Pi 5 +
  Hailo-8L, same speed limit, proven to work).
- **CM4 and CM5 use the same connector family but different pin
  layouts** (~23 pins differ) — confirmed no connector wiring work carries
  over between them if the choice of module is ever revisited.
- **The CM5 4GB module hit a stock shortage** — the official price
  difference between the 2GB and 4GB versions is only about $25, but
  resellers were marking the 4GB version up over $100 above the 2GB price
  while it was sold out. Decision: bought the 4GB/32GB WiFi version once
  reasoned through (real risk reduction for heavy on-device tasks like
  compiling OpenCV from source, which can run out of memory on 2GB).
- **International shipping-forwarder websites inflate part cost badly** —
  a $99 Hailo-8 listing came out to $154.33 after a $55.33 forwarder
  shipping charge (specifically UP Products/up-shop.org). Regular
  Amazon/Mouser/DigiKey listings are the better price comparison going
  forward.
- **M.2 key-adapter cards (a different kind of expansion card for PCs) are
  unrelated hardware** — not to be confused with the M.2 socket connector
  that goes directly on the carrier board. Worth remembering if future
  parts research turns up similar-looking parts.
- **All three main connectors confirmed available on JLCPCB/LCSC**
  (double-checked against DigiKey), as of 2026-07-25:
  - **CM5 connector (DF40)**: **Amphenol ICC 10164227-1001A1RLF** (100-pin,
    0.4mm spacing, receptacle) — the CM5 uses this exact part, not the
    similar-looking Hirose part used on CM4. According to a Raspberry Pi
    engineer, the two are physically interchangeable, but the Amphenol
    version is rated for more current on the CM5. Need two of them. JLCPCB
    part **C6782225**.
    **Verified 2026-09-29:** both project symbols have 100 unique physical pins
    and both use the correct 100-pad footprint. Its 0.40 mm pitch, 0.20 mm x
    0.70 mm lands, 19.60 mm contact span, and 3.08 mm row-center spacing match
    the Amphenol recommended PCB layout. This component is approved as-is for
    placement and routing; do not substitute or redraw it.
  - **Hailo-8L M.2 socket**: **UMAX 91302-42-067RDM** (67-pin, 0.5mm
    spacing, sized for the 2242 card length). The Hailo-8L's dual-keyed
    card physically fits this single-keyed socket by design — dual-keying
    exists exactly so a card like this can fit either kind of socket — so
    no special part is needed. JLCPCB part **C601195**.
  - **Camera connector (CSI-2 flex cable connector):** current selected part
    is Hirose **FH55-22S-0.5SH**, LCSC **C5182313**, a 22-position 0.5 mm
    bottom-contact front-flip connector. Verify contact orientation against
    the selected Raspberry Pi camera cable before PCB release. The older
    FH12/C596813 note is superseded.
- **Power-input, debug/control wiring, and local-regulator parts
  researched (JLCPCB/LCSC, cross-checked against DigiKey), 2026-07-25:**
  - **Power negotiation chip**: CH224K, LCSC C970725 — confirmed
    resistor-set, no firmware needed, as planned.
  - **Protection chip**: TPS25940 (LCSC C2867756) found but only rated for
    18V — under the 20V a charger could theoretically negotiate. TPS25947
    (rated to 23V) is the right part, but stock wasn't confirmed yet; still
    open.
  - **Voltage converter**: TPS54560 (LCSC C31966, rated to 60V,
    well-stocked) for the 5V/5A main rail — needs an external inductor and
    diode.
  - **Surge protector**: USBLC6-2SC6 (LCSC C7519) for the power line and
    data lines; a separate small protection chip for the USB data lines
    (TPD4E02B04-type) not yet confirmed in stock.
  - **Debug port**: plain 2.54mm 3-pin through-hole header, LCSC C49257.
    External adapter: CP2102/FT232RL-type with a 3.3V/5V switch, verify
    the switch position before connecting (default position varies by
    board).
  - **Camera control-wire resistors (superseded 2026-09-08)**: the earlier
    conclusion was that the carrier must add 1.8kΩ pull-ups. The official
    [CM5 datasheet](https://datasheets.raspberrypi.com/cm5/cm5-datasheet.pdf)
    instead specifies internal 1.8kΩ pull-ups from SCL0 and SDA0
    to `CM5_3.3V`, so do not add another pair unless later signal-integrity
    testing establishes a need. Parallel 1.8kΩ pairs would produce an
    unnecessarily strong 900Ω effective pull-up.
  - **Hailo-8L's real power draw**: 6.6W / 2A max at 3.3V, 1.5W typical
    (from the chip's own datasheet, `Datasheets/4746521.pdf`) — much higher
    than the "few hundred mA" first assumed. Rules out a simple linear
    regulator for that power rail. The converter selection was closed on
    2026-09-08 with TPS54302DDCR, C311983, rated 3A.
  - **Camera power rail**: AP2112K-3.3TRG1 linear regulator (LCSC C51118,
    600mA) supplies 3.3V to CSI pin 22. The older possible-1.8V carrier rail
    is not required for the standard Raspberry Pi camera connection.
  - **Power-sequencing switch chips**: TPS22965 (6A, LCSC C347592) for the
    M.2 rail, TPS22918 (2A, LCSC C131941) for the camera rail.

**Later corrections (superseded by Session 3, 2026-07-30):**
- **Power negotiation chip**: switched from CH224K to CH224A for better
  voltage safety margin — see "Decisions locked" above.
- **Voltage converter**: switched from TPS54560 to MP2329GG-Z — see
  "Decisions locked" above.
