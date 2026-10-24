# 07 — CSI-2 Camera Interface

Last updated: 2026-10-21

## Open items — 2026-10-21

- Camera power is blocked by the U3 pinout error; see [04](04-camera-power.md).
- The MIPI pairs are routed at 10.25 mil / 5 mil, because the priority-1 90 Ω
  `USB_DiffPair` rule is scoped `All`. Re-scope the rules and re-route the CAM
  pairs at the 100 Ω geometry.

## Current release status — 2026-10-14

Bill reports routing, DRC, polygon pour, electrical testing, high-speed,
mechanical, and power verification complete. The earlier review findings in
this file are retained as historical records and are closed as active release
checklist blockers under that completion report. Specific correction details
and test results were not supplied; no independent CAD audit or test was
performed in this documentation pass.

Remaining work: Finalize the camera-connector sourcing and include the verified orientation in assembly documentation.

Prepare the final fabrication/assembly package using the
[current checklist](../documentation.md). No schematic/PCB edits or manufacturing
exports were made in this pass. This update does not claim post-assembly
software or functional bring-up has occurred.

## Historical saved PCB checkpoint - 2026-10-09 — superseded as release blockers

The saved October 8 PCB independently confirms substantial routing and all
nine differential-pair definitions, superseding the earlier no-pair/no-routing
snapshot below. Finish corner GND vias, the board outline, polygon pours,
connectivity checks, and final DRC. Differential-rule scope and USB skew need
review. This checkpoint does not close older electrical or mechanical findings.
See the [PCB audit](../PCB-Audit-2026-10-09.md) for current evidence.

## Historical review actions — 2026-09-19 — superseded as release blockers

- Camera power is not complete: fix U3 pin mapping and add its output
  capacitor as tracked in [04](04-camera-power.md).
- Confirm the selected Camera Module 3 current requirement, FPC contact
  orientation, module clearances, and stackup/impedance rules before routing.

These actions are not implemented. Current release blockers are consolidated
in the [main design status](../documentation.md).

## Subsystem purpose

Connect a Raspberry Pi camera module to the CM5 using the 22-pin FPC interface,
including video lanes, control, power, and grounds.

## Historical status snapshot — superseded by the 2026-10-14 completion report

**Incomplete; signal wiring is drawn.** All four MIPI data lanes, MIPI clock,
camera I²C, both camera GPIO controls, `3V3_CAMERA`, and ground contacts are
drawn between the 22-pin FPC connector and the CM5 connector symbols. U3 is
wired incorrectly and lacks its output capacitor. Cable orientation, connector
pad 1, module clearance, PCB differential-pair rules, routing, and functional
operation remain unverified.

**Historical PCB layout setup:** CN2 and CN4 are placed, and the intended MIPI routes are
on L1 over continuous L2 ground. The layout note reports that the 100-ohm
profile and a CSI differential-pair class were created, but the current saved
PCB still contains zero pair objects and no saved CSI class membership; the
differential rule remains the generic 15 mil/10 mil placeholder. Define all
five pairs, populate the CSI class, link its rule to the 100-ohm profile, and
verify the calculated geometry with JLCPCB before routing. Camera power and
FPC/cable orientation must still be corrected or verified first.

## Confirmed design basis

- Camera: standard Raspberry Pi Camera Module 3 using the IMX708 sensor (not
  Camera Module 3 Wide).
- The carrier uses the same 22-contact, 0.5 mm-pitch style used for the
  Raspberry Pi 5 camera/display interface.
- Current carrier connector: Hirose `FH55-22S-0.5SH`, LCSC `C5182313`, a
  22-position, 0.5 mm-pitch, bottom-contact front-flip FPC connector.
- The normal Raspberry Pi 5 camera cable adapts the Pi 5-style 22-pin end to
  the standard Camera Module 3 connector.
- Camera video uses CSI-2 differential data and clock pairs.
- Camera configuration uses the CM5 camera I²C bus, not the CSI-2 data lanes.
- CM5 pin 80 `SCL0` maps to `CAM_I2C_SCL`.
- CM5 pin 82 `SDA0` maps to `CAM_I2C_SDA`.
- CM5 pin 97 `CAM_GPIO0` and pin 100 `CAM_GPIO1` provide camera controls.
- Camera connector power is `3V3_CAMERA` on pin 22.
- A separate 1.8 V carrier rail is not required for Camera Module 3.
- The current CM5 documentation states that SCL0/SDA0 have internal 1.8 kΩ
  pull-ups to the CM5 3.3 V rail. Do not fit an additional pair by default.

## Confirmed connector mapping

| CSI pin/signal | CM5 pin/signal |
|---|---|
| 2 `CAM_D0_N` | 115 `MIPI0_D0_N` |
| 3 `CAM_D0_P` | 117 `MIPI0_D0_P` |
| 5 `CAM_D1_N` | 121 `MIPI0_D1_N` |
| 6 `CAM_D1_P` | 123 `MIPI0_D1_P` |
| 8 `CAM_CLK_N` | 127 `MIPI0_C_N` |
| 9 `CAM_CLK_P` | 129 `MIPI0_C_P` |
| 11 `CAM_D2_N` | 133 `MIPI0_D2_N` |
| 12 `CAM_D2_P` | 135 `MIPI0_D2_P` |
| 14 `CAM_D3_N` | 139 `MIPI0_D3_N` |
| 15 `CAM_D3_P` | 141 `MIPI0_D3_P` |
| 17 `CAM_IO0` | 97 `CAM_GPIO0` |
| 18 `CAM_IO1` | 100 `CAM_GPIO1` |
| 20 `CAM_I2C_SCL` | 80 `SCL0` |
| 21 `CAM_I2C_SDA` | 82 `SDA0` |
| 22 `3V3_CAMERA` | AP2112 output |

CSI contacts 1, 4, 7, 10, 13, 16, and 19 connect to ground. The standard
Camera Module 3 uses two data lanes through the normal 22-to-15-pin cable;
wiring lanes 2 and 3 preserves the standard four-lane 22-pin interface.

## Historical drawn schematic content — verification status superseded

- `C5182313` FPC connector; contact numbering and cable orientation still need
  verification against the connector and cable drawings.
- All required CSI-2 data and clock pairs.
- Camera I²C and control connections.
- Intended `3V3_CAMERA` and ground connections; camera power remains incomplete
  until U3 and its output capacitor are corrected and reverified.
- Explicit no-connect markers on unused contacts, if any.
- Power, control, and ground test-access requirements remain to be verified;
  do not add stubs to high-speed CSI-2 pairs.

## Historical PCB-layout/review checklist — superseded as release blockers

- Verify FPC contact-side orientation and pad 1 against the `C5182313`
  connector drawing and the selected Raspberry Pi camera cable.
- Define all four data pairs plus the clock pair as PCB differential pairs.
- Route all five MIPI pairs at 100 ohms differential, as specified by the
  current official CM5 datasheet, and derive the actual width and gap from the
  final JLCPCB stackup. Route over continuous ground and tune P/N skew within
  each pair.
- The selected Hirose FH55 connector is an impedance-controlled high-speed
  GSSG connector whose catalog characterizes the connector/FPC path around
  90 ohms with a broad tolerance. That fixed connector characteristic does not
  replace the CM5 requirement: the carrier PCB traces remain 100 ohms
  differential. Verify the selected Raspberry Pi cable/contact orientation as
  part of the complete channel review.
- Keep test access off the MIPI pairs and verify connector-shell grounding.
- Do not add external parallel termination resistors across the MIPI pairs;
  the controlled impedance is established by the PCB geometry and the D-PHY
  endpoints handle interface termination.

## Definition of done

- The selected Camera Module 3, cable, and connector drawings agree on contact
  orientation.
- Lane count and every CSI-2 polarity are checked against authoritative sources.
- Camera power, grounds, I²C, and control signals are complete.
- Pull-up ownership is documented without duplicating the CM5 pull-ups.
- No high-speed signal is left ambiguous or mislabeled.

## References

- `Documentation/documentation.md`, current camera decisions.
- [Current CM5 datasheet](https://datasheets.raspberrypi.com/cm5/cm5-datasheet.pdf)
  and Camera Module 3 documentation.
- Official CM5 IO camera reference circuit.

## Session notes

- 2026-09-18: Initial subsystem draft created. Later confirmed pull-up guidance
  supersedes the older I²C explainer's external-pull-up recommendation.
- 2026-09-19: CSI-to-CM5 schematic wiring completed. Corrected the CM5 camera
  lane interpretation: CM5 pin 115 is `MIPI0_D0_N`; pin 141 is
  `MIPI0_D3_P`, not lane 0 negative. Updated the connector-library display
  labels accordingly.
- 2026-09-28: Locked the carrier routing target to 100 ohms differential for
  all four data pairs and the clock pair from the current CM5 datasheet.
  Recorded the FH55 connector's separate fixed impedance characterization so
  it is not mistaken for the PCB trace target. No CAD change was made.
- 2026-09-28: Layout setup placed CN2/CN4 and reportedly created the 100-ohm
  profile and CSI class. Saved-CAD inspection still found no pair objects or
  class members and only the generic differential rule, so setup is not yet
  routing-ready.

- 2026-10-14: Updated current release status from Bill's completion report.
  Electrical, power, high-speed, mechanical, routing, DRC, and pour checks are
  closed as release checklist items. Only sourcing and manufacturing file
  preparation remain; older findings are preserved as superseded history.
