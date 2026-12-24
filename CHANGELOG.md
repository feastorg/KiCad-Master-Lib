# Changelog

Notable changes to KiCad-Master-Lib.

Format: [Keep a Changelog](https://keepachangelog.com/)

This repository had no formal releases through most of its history, so earlier entries are
grouped by dated development era rather than by version.

---

## [Unreleased]

### Added

- `TerminalBlock_Phoenix_MPT-0,5-2-2.54_1x02_P2.54mm_Horizontal_D1.2mm` and
  `TerminalBlock_Phoenix_MPT-0,5-4-2.54_1x04_P2.54mm_Horizontal_D1.2mm` in `KMLib_Connectors`: KiCad
  10's footprints with 1.2 mm holes in place of 1.1 mm. KiCad's 3D model draws the pin 0.9 x 0.5 mm,
  1.03 mm across the corners, and a 1.1 mm hole can come out at 1.02 mm. I have no Phoenix drawing of
  the pin. The pads stay 2.2 mm, a 0.50 mm ring. For Slice_RLHT (1725656) and Slice_RLAY (1725672).
  On the two-pole one, KiCad's model has two 1.1 mm round pegs. The two peg holes go from 1.1 to 1.3 mm.
- `RV_Disc_D12mm_W5.1mm_P7.5mm_D1.0mm` in `KMLib_Passives_THT`: KiCad 10's varistor footprint with
  1.0 mm holes in place of 0.8 mm, which can come out at 0.72 mm. For the TDK S10K275 on Slice_RLHT.
  I have no TDK drawing of the lead on file; I expect 0.8 mm. The pads stay 1.8 mm, a 0.40 mm ring.
- `TO-220-3_Horizontal_TabDown_D1.3mm` in `KMLib_IC_THT`: KiCad 10's footprint with 1.3 mm lead holes
  in place of 1.1 mm. Infineon allows the IRLZ34N's lead up to 1.01 x 0.61 mm, 1.18 mm across the
  corners. The pads stay 1.905 x 2.0 mm, a 0.30 mm ring. For Slice_IAQM.
- `TerminalBlock_Phoenix_MKDS-1,5-2-5.08_1x02_P5.08mm_Horizontal_D1.4mm` and
  `TerminalBlock_Phoenix_MKDS-1,5-3-5.08_1x03_P5.08mm_Horizontal_D1.4mm` in `KMLib_Connectors`: KiCad
  10's footprints with 1.4 mm holes in place of 1.3 mm. Phoenix gives a 0.9 x 0.9 mm pin for the
  1715734, 1.27 mm across the corners, and JLC's holes can come out 0.08 mm small, so 1.3 mm can be
  1.22 mm. The pads stay 2.6 mm, a 0.60 mm ring. For Slice_SERV and Slice_SOLR (two poles) and
  Slice_RLAY (three).
- `Pololu_Breakout-16_15.2x20.3mm_Socket_D1.02mm` in `KMLib_Boards_Modules`: a StepStick driver on
  two 1x08 sockets, for Slice_STPC and Slice_STEP. It is KiCad 10's
  `Module:Pololu_Breakout-16_15.2x20.3mm` with 1.02 mm holes in place of 0.8 mm. Sullins gives
  1.02 mm for the PPTC081LFBN-RC, whose 0.75 x 0.40 mm tails are 0.85 mm across the corners and do
  not enter a 0.8 mm hole. The pads stay 1.6 mm, a 0.29 mm ring. The 3D model shows the module
  without its sockets.
- `TerminalBlock_TE_282834-4_1x04_P2.54mm_Horizontal_D1.2mm` in `KMLib_Connectors`: KiCad 10's
  `TerminalBlock_TE_282834-4_1x04_P2.54mm_Horizontal` with 1.2 mm holes in place of 1.1 mm, for the
  Dorabo DB125-2.54-4P on Slice_STPC. Dorabo's drawing gives 1.20 mm for its 0.85 x 0.50 mm pin.
  The outline is still the TE part's, 6.5 mm deep; Dorabo's is 6.3 mm.
- `TLV803SDBZR_Supply_Supervisor` in `KMLib_IC_Power`: TI's TLV803S supply supervisor, 2.93 V,
  for the e-stop of Slice_SERV's servo supply. The reset output is active low and open drain, with
  no internal pull-up; KiCad's stock `Power_Supervisor` library has no open-drain part in this
  pinout but Microchip's MCP130, which has a pull-up inside. Pins follow datasheet SBVS157E,
  "Pin Functions" (TLV803, DBZ): 1 GND, 2 RESET, 3 VDD. The footprint is KiCad's
  `Package_TO_SOT_SMD:SOT-23`.
- `ADS7844E_12-bit_ADC` in `KMLib_IC_Analog`: TI's ADS7844 12-bit, 8-channel SPI ADC, for
  Slice_IOAC. Pins follow datasheet SBAS100A, "Pin Descriptions" (SSOP/QSOP-20). The footprint
  is KiCad's `Package_SO:SSOP-20_3.9x8.7mm_P0.635mm`.
- `Abracon_AOTA-B201610S` in `KMLib_Passives_SMD`: Abracon's 2.0 x 1.6 mm inductor, for the core
  regulator of nano-2354b's RP2354B. It is KiCad 10.0.8's `Inductor_SMD:L_Abracon_AOTA-B201610S`
  with the same pads, silkscreen and courtyard and no 3D model: the KiCad 10.0.4 image that CI
  runs does not have that footprint. The part has a marked end, which a board must show itself.
- `LM74800QDRRRQ1_Ideal_Diode_Controller` in `KMLib_IC_Power`: TI's LM74800-Q1 controller for two
  back-to-back N-channel MOSFETs, an ideal diode and a load switch in one, for Slice_SERV's
  external servo supply (feastorg/Slice_SERV#2); neither KiCad's stock libraries nor this one
  has an LM7480 symbol. Pins follow datasheet SNOSD95C, Table 6-1 (DRR-12, WSON): 1 DGATE,
  2 A, 3 VSNS, 4 SW, 5 OV, 6 EN/UVLO, 7 GND, 8 HGATE, 9 OUT, 10 VS, 11 CAP, 12 C, 13 RTN. RTN is
  the exposed pad and a no-connect pin: tying it to ground defeats the reverse polarity
  protection (section 10.4). The gate and MOSFET pins sit on the top edge in the order of the
  two MOSFETs above them. The footprint is KiCad's
  `Package_SON:WSON-12-1EP_3x3mm_P0.5mm_EP1.5x2.5mm`. Against TI's land pattern DRR0012E its
  exposed pad is 1.5 mm wide where TI draws 1.3 mm, and its terminal pads are 0.875 mm long
  where TI draws 0.62 mm; pitch, pad width and exposed pad length are the same, and 0.25 mm
  stays between the exposed pad and the terminals.
- `TPS2553DBVR_Current_Limited_Switch` in `KMLib_IC_Power`: TI's TPS2553 current-limited
  power switch in SOT-23-6, for Slice_USBP's port switches (feastorg/Slice_USBP#2); neither
  KiCad's stock libraries nor this one has a TPS2552/3 symbol. Pins follow datasheet
  SLVS841G, Table 5-1 (TPS2553, SOT-23 column): 1 IN, 2 GND, 3 EN, 4 FAULT, 5 ILIM, 6 OUT.
  IN and GND are power inputs, OUT a power output, EN an input, FAULT open collector, ILIM
  passive. The footprint is KiCad's `Package_TO_SOT_SMD:SOT-23-6`.
- `PinHeader_2x02_P2.54mm_Vertical_RoundPad1.4mm` in `KMLib_Connectors`: the first double-row
  round-pad header, for protokit's prog-atmega328-attiny-isp (feastorg/protokit#83), whose
  2x2 power header has pad 1 on the centre of a rounded board corner (1.27 mm radius):
  KiCad's square 1.7 mm pad 1 comes within 0.07 mm of the edge there, the round 1.4 mm pad
  keeps 0.57 mm. Every pad is round, 1.4 mm on a 1.0 mm hole, numbered as KiCad's
  `PinHeader_2x02_P2.54mm_Vertical` (1 and 2 across the first row), with no silkscreen; the
  fabrication outline, courtyard, text and 3D model are KiCad's. Written by the same
  generator, which reproduces the 1x01, 1x03, 1x05, 1x08 and 1x10 byte for byte.
- `Pad_SMD_1.0mm_Square_NoPaste` in `KMLib_Proto`: `Pad_SMD_1.0mm_Square` without its solder
  paste opening (pad on F.Cu and F.Mask only), for prototyping pads that a stencil should leave
  bare, as on protokit's SOIC/TSSOP proto widgets (feastorg/protokit#51), which carry 97 to 185
  of them. Otherwise the same footprint: 1.00076 mm square, no courtyard, references hidden.
- `CUI_RCJ-041` in `KMLib_Connectors`: the Same Sky (formerly CUI Devices) RCJ-041 right-angle
  RCA jack, moved here from protokit's conn-rca, which had kept it in its own library since
  feastorg/protokit#41, so that conn-rca and conn-combo-rca2-audio35-5p-2sw
  (feastorg/protokit#50) share it. It follows the RCJ-04 series datasheet (rev 1.07,
  10/15/2026). Pin 1, the sleeve, is a 1.3 x 2.5 mm slot across the axis, 4 mm behind the
  housing front; pin 2, the centre contact, a 1.0 x 2.5 mm slot along the axis, 4.5 mm behind
  pin 1. The housing front sits on the board edge, and the board outline must draw the two
  1.8 x 1.7 mm notches for the housing's front tabs, 3.35 to 5.15 mm either side of the axis.
  The pads and graphics are conn-rca's, unchanged; only the name, description and tags are
  new. It has no 3D model.
- `MCP16252T-I-CH_Boost_Regulator` in `KMLib_IC_Power`: Microchip's MCP16252 synchronous
  boost regulator in SOT-23-6, for protokit's pwr-mcp16252-boost-sot23 (feastorg/protokit#54);
  neither KiCad's stock libraries nor this one has an MCP16251/2 symbol. Pins follow
  datasheet DS20005173B, Table 3-1 (SOT-23 column): 1 SW, 2 GND, 3 EN, 4 VFB, 5 VOUT, 6 VIN.
  VIN and GND are power inputs, VOUT a power output, EN and VFB inputs, SW passive. The
  MCP16251 (true output disconnect in shutdown, where the MCP16252 bypasses input to
  output) has the same pins. The graphics are KiCad's `MCP1640x-xCHY`, whose SOT-23-6
  pinout is the same; the footprint is KiCad's `Package_TO_SOT_SMD:SOT-23-6`.
- `PinHeader_1x03_P2.54mm_Vertical_RoundPad1.4mm` in `KMLib_Connectors`: the 1x03 of the
  round-pad `PinHeader_1x01_P2.54mm_Vertical_RoundPad1.4mm` and
  `PinHeader_1x05_P2.54mm_Vertical_RoundPad1.4mm`, for protokit's pwr-mosfet-dpak-pwm
  (feastorg/protokit#54), whose two end pins sit on the centres of the board's rounded
  corners (1.27 mm radius), where KiCad's square 1.7 mm pad 1 would come within 0.07 mm
  of the edge. Written by the same generator, which reproduces the 1x01 and 1x05 byte
  for byte.
- `PinHeader_1x08_P2.54mm_Vertical_RoundPad1.4mm` and `PinHeader_1x10_P2.54mm_Vertical_RoundPad1.4mm`
  in `KMLib_Connectors`: the 1x08 and 1x10 of the round-pad headers, for protokit's SOIC/TSSOP
  adapters (feastorg/protokit#51), whose header rows end on the centres of the board's
  rounded corners (1.27 mm radius): KiCad's square 1.7 mm pad 1 would come within 0.07 mm
  of the edge, the round 1.4 mm pad keeps 0.57 mm. Written by the same generator, which
  reproduces the 1x01, 1x03 and 1x05 byte for byte.
- `SOIC-16_DualLand_3.9x9.9mm_7.5x10.3mm_P1.27mm` in `KMLib_IC_SMD`: one land that takes a
  16-pin SOIC of either body, 3.9 mm (JEDEC MS-012AC) or 7.5 mm (MS-013AA), for protokit's
  SOIC-16 adapters (feastorg/protokit#51). The lands are those of the adapters' upstream
  design (stefan-lochbrunner/breadboard-widgets, `SOIC-16NW`): 0.6 x 3.56 mm rectangles at
  1.27 mm pitch, rows 7.56 mm apart, each running 2.0 to 5.56 mm from centre. A narrow
  body's foot (MS-012, E 5.8-6.2 mm, L 0.40-1.27 mm) lands toe first: all of a 0.40 mm
  foot, at least 0.9 mm of a 1.27 mm one, whose heel can fall up to 0.37 mm inboard of the
  land (no heel fillet). The land reaches 0.235 mm past the wide body's lead tips at the
  largest E (5.325 mm, MS-013 E 10.0-10.65 mm). The silkscreen,
  fabrication outline, text and 3D model are KiCad's `SOIC-16W_7.5x10.3mm_P1.27mm` (the 3D
  model shows the wide body); a second fabrication outline draws the 3.9 x 9.9 mm body. The
  courtyard is 0.25 mm beyond the lands across the rows and beyond the wide body along them
  (11.62 x 10.8 mm).
- `PinHeader_1x01_P2.54mm_Vertical_RoundPad1.4mm` and `PinHeader_1x05_P2.54mm_Vertical_RoundPad1.4mm`
  in `KMLib_Connectors`: straight 2.54 mm pin headers with every pad round, 1.4 mm on a
  1.0 mm hole, for breadboard widgets whose pins sit at a routed edge (feastorg/protokit#55).
  KiCad's stock headers have a square 1.7 mm pad 1, whose corner comes within 0.06 mm of a
  strip end rounded about the pin, and 1.7 mm round pads come within 0.10 mm of an edge
  0.95 mm from the pin; a 1.4 mm pad keeps 0.25 mm in both. The fabrication outline,
  courtyard, text and 3D model are KiCad's `PinHeader_1x0N_P2.54mm_Vertical`'s; there is no
  silkscreen outline or pin-1 mark, which at such an edge would fall off the board.
- `FM22L16-55-TG_FRAM` (Infineon, formerly Cypress, FM22L16 4-Mbit 256K x 16 F-RAM,
  2.7 to 3.6 V, 55 ns, TSOP-II-44) in `KMLib_IC_Digital`, for protokit's
  ic-tsopii44-adapter (feastorg/protokit#52). Pins follow datasheet 001-86188 Rev. *H,
  Figure 1 and Pin Definitions: 1-5 A4-A0, 6 ~CE, 7-10 DQ0-DQ3, 11 VDD, 12 VSS, 13-16
  DQ4-DQ7, 17 ~WE, 18-22 A17-A13, 23-27 A12-A8, 28 ~ZZ, 29-32 DQ8-DQ11, 33 VDD, 34 VSS,
  35-38 DQ12-DQ15, 39 ~LB, 40 ~UB, 41 ~OE, 42-44 A7-A5. Address and control pins are
  inputs, DQ bidirectional; pins 33 and 34 are hidden passive pins stacked on 11 and 12, as
  KiCad's own TSOP-II memories have them. The footprint is KiCad's
  `Package_SO:TSOP-II-44_10.16x18.41mm_P0.8mm`. It fits the datasheet's package 51-85087
  (Figure 17: body 10.058-10.262 x 18.313-18.517 mm, lead tips 11.735-11.938 mm apart, feet
  0.406-0.597 mm, leads 0.30-0.40 mm at 0.8 mm): its 0.55 mm lands run 4.825 to 6.35 mm off
  centre, from inside the innermost heel (5.27 mm) to past the outermost lead tip (5.97 mm).
  The CY7C1021BV33/CV33 64K x 16 SRAMs share the package, power and bus pins but differ in
  pins 18-23 and 28 (A15-A12 on 18-21, NC on 22, 23 and 28) and in names (BHE/BLE for
  UB/LB, I/O1-I/O16 for DQ0-DQ15); on a board laid out for those SRAMs, pin 28 (the
  FM22L16's ZZ) must be tied high.
- Nineteen prototyping footprints in `KMLib_Proto` and one logo in `KMLib_Aesthetic`, taken
  from the protokit boards that used them, so that those boards can link every proto footprint
  to this library (feastorg/protokit#4, #21). Each is the version most of the board's copies
  carried, put back in library form; the copies differed only in pad order, reference text
  thickness and boldness, and, on one AltbierProto bus, two extra silk labels.
  - Matrix protoboard (electroniceel/protoboard): `Matrix_TH_0.8mm`,
    `Matrix_TH_0.8mm_ThinBack`, `Matrix_PadBetween_Spiked`, `Matrix_PadBetween_Spiked_OneSide`,
    `Matrix_CenterPad_Spiked`, `Matrix_CenterPad_Spiked_OneSide`. `Matrix_TH_0.8mm_ThinBack`
    is one pad with a front/inner/back padstack: a 1.4 mm ring on F.Cu and 1.1 mm on B.Cu
    around a 0.8 mm plated hole, in a 2.2 mm back mask opening. The source drew it as two
    stacked pads, one per side, which KiCad 10 turns into copper on both sides.
    `Matrix_CenterPad_Spiked_OneSide` is one custom pad, the rectangle as its anchor and the
    six spikes as polygons, as `Matrix_CenterPad_Spiked` is. The source drew it as seven pads
    numbered 1, two at the same position and size, and KiCad's library comparison flagged
    identical board copies at a count that changed between runs (95 to 112 on protokit's
    one-sided 10x24 matrix board). The copper and mask opening are the same
    (feastorg/protokit#34).
  - AltbierProto: `Bus_TH_1x10_2Groups_Gap12.7mm_2.54mm`, `Bus_TH_1x4_2Groups_2.54mm` (a row
    of pads in groups that each share a pad number, so a group is one node), and
    `Header_TH_2x30_2.54mm`.
  - OLIMEX SMT-PROTOBOARD: `0805_Compact_TH_SquarePad`, `Bus_TH_1x2_2.54mm`, and
    `OSHW_Logo_Olimex` in `KMLib_Aesthetic`.
  - kicad-proto-pcb (project-board-grid-smt): `Hole_TH_2.0mm_Pad3.0mm`,
    `Pad_SMD_1.0mm_Square`, `Pad_TH_2.0mm_Square_Drill0.9mm`, `SOIC_1.27mm_6Pad_SMD`,
    `SOT-23_6Pad_SMD`, `TQFP_0.8mm_64_SMD_Fanout`.
  - sporniket/protoboard: `Row_TH_1x34_2.54mm`, `Row_TH_1x6_2.54mm`.

  Value matches each footprint's name, each has a description and tags of its own, every
  reference is hidden (a matrix pad would print one), and `attr` follows the pads
  (through-hole when any pad is plated through, SMD otherwise; the logo is board-only, as most
  of the library's logos are). Model paths point at KiCad 10's 3D library. The matrix
  footprints and the buses have no model: some of their sources put a pin header there.
  The courtyards of the three AltbierProto footprints and `Bus_TH_1x2_2.54mm` run 1.27 mm
  from the outer pad centres, the edge of each pad's 2.54 mm grid cell, so copies tiled at
  2.54 mm touch and do not overlap (feastorg/protokit#44). The source drew them 0.05 to
  0.54 mm further out, and DRC (KiCad 10.0.8) reported 199 courtyards_overlap errors, its
  cap, on protokit's project-board-altbier; 47 remain, where that board places its left
  column of `Bus_TH_1x4_2Groups_2.54mm` 0.01 to 0.03 mm off the grid of the
  `Bus_TH_1x10_2Groups_Gap12.7mm_2.54mm` column beside it. KiCad does not report
  courtyards that only touch.
- `HRO_TYPE-C-31-M-12` in `KMLib_Connectors`: the HRO TYPE-C-31-M-12 16-pin USB 2.0 Type-C
  receptacle (LCSC C165948). It is KiCad's `Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12`
  with one change taken from HRO's TYPE-C-31-M-12 drawing (rev A, 2020-12-08): the two rear
  shell slots are drilled 0.6 x 1.4 mm, as its recommended PCB layout gives them, where KiCad
  drills 0.6 x 1.2 mm. The drill is the drawing's; the pad, 1.0 x 1.8 mm (KiCad's is
  1.0 x 1.6 mm), keeps KiCad's 0.2 mm margin around it, where the drawing gives 0.9 x 1.7 mm.
  The side silk lines end 0.15 mm further out, 0.236 mm clear of the rear slot pads and
  0.219 mm of the front ones. The contact lands, NPTH pegs, slot positions and courtyard are
  KiCad's and differ from the drawing; #47 tracks moving them. It has no 3D model: KiCad's
  footprint names `Connector_USB.3dshapes/USB_C_Receptacle_HRO_TYPE-C-31-M-12.step`, which
  KiCad 10's 3D library does not hold. Pad numbers match KiCad's
  `Connector:USB_C_Receptacle_USB2.0_16P` (A1, A4-A9, A12, B1, B4-B9, B12, SH). Its geometry
  and silk are identical to the copy nano-4809 J1 carries in its own board library; the name,
  fields and model block differ.
- `Cable_Exit_W7.0mm` and `Cable_Exit_W9.0mm` in `KMLib_Mechanical`, cable-exit markers like the
  W5.1/W5.4 pair: 7.0 mm for a shielded Cat5e patch cable (about 6 mm) leaving an RJ45 plug that
  stays inside the case, 9.0 mm for a round-jacketed 16-way cable (about 8 mm) leaving a 2x8 IDC
  plug. For Slice_STPC r2's encoder ports and AUX header.
- Box 3D models in `Connectors.3dshapes` for two connectors with no vendor or KiCad model, each
  in its KiCad footprint's frame: `RJ45_Connfly_DS1128-09.step` (16.4 x 15.75 x 13.1 mm, Connfly
  drawing C-DS1128-09-XXXX-X-B, for `Connector_RJ:RJ45_Connfly_DS1128-09-S8xx-S_Horizontal`) and
  `TerminalBlock_282834-4_DB125.step` (10.64 x 6.30 x 8.40 mm, DORABO DB125-2.54-4P drawing T0-1,
  for `TerminalBlock_TE-Connectivity:TerminalBlock_TE_282834-4_1x04_P2.54mm_Horizontal`). A board
  points its footprint at `${KMLIB_LOCAL}/3dmodels/Connectors.3dshapes/...` for the case height
  check.
- `KMLib_Mechanical`, a footprint library for markers with no copper, and in it
  `Cable_Exit_W5.1mm` and `Cable_Exit_W5.4mm`: cable-exit markers for the slice case
  (bread-mechanical#27). Each marks where a cable from a plug that stays inside the case leaves
  through the front panel. No pads, no 3D model, `board_only`, `exclude_from_pos_files` and
  `exclude_from_bom`. The origin goes on the board's front edge at the middle of the cable's
  crossing, the cable leaving toward +x. The F.CrtYd runs from the edge to 2.3 mm past it,
  through the panel face, and is as wide as the cable's span along the edge there. A board
  excepts `zones.front_edge:<ref>` for it and declares the cable's top in `slice.yaml`
  `hardware.heights`; the case library then notches the panel 0.5 mm wider on each side and
  0.5 mm above that height. The widths are the two the ACAR probe coax needs (2.8 mm RG-174):
  5.4 mm crossing straight at 40 degrees on Slice_ACAR_L2L, 5.1 mm on Slice_ACAR_S2L, where the
  coax bends toward the panel on a 15 mm radius.
- `CP_Radial_D8.0mm_P3.50mm_Horizontal` in `KMLib_Passives_THT`: an 8 mm radial electrolytic laid
  flat on the board, for boards with no room for an upright can. Pads are those of KiCad's
  `Capacitor_THT:CP_Radial_D8.0mm_P3.50mm`. The can lies on +y beside its leads, which bend 1.5 mm
  from the can: body 8.0 x 11.5 mm (Fab and silk), courtyard 8.5 x 14.55 mm from 1.05 mm behind the
  lead row, 8.0 mm high off the board. KiCad's library has no laid-flat radial model, so the
  footprint uses the stock `CP_Radial_D8.0mm_P3.50mm.step`, turned -90 deg about x, lifted 4 mm and
  stretched 1.4375x along its axis to the 11.5 mm can (the stretch also lengthens its leads). First
  use: Loaf_x004 C1/C2 (Rubycon 25ZLH330MEFC8X11.5).
- `Atlas_EZO_Carrier_Gen2_Mount_3-16in` in `KMLib_Boards_Modules`: the Atlas EZO carrier mount
  for 3/16 in (4.78 mm) #4-40 female-female hex standoffs (RAF 2052-440-AL or equal) in place of
  the kit's 11 mm, which put the carrier and its EZO 22.7 mm above the board, over the 21.57 mm
  slice case roof. Pads, courtyards and graphics are those of `Atlas_EZO_Carrier_Gen2_Mount`,
  which is unchanged. Its model, `Boards_Modules.3dshapes/EZO_Carrier_Board_Electrically_Isolated_NoStandoffs.STEP`,
  is Atlas's `Electrically Isolated EZO Carrier Board.STEP` (2021, assembly `Iso-carry_Type-II`)
  with its four standoff solids removed, in the same coordinates, so it sits at offset z -21.932
  (carrier PCB bottom at model Y 26.712, seated 4.78 mm up). It is the older carrier revision:
  it still has the RO-0505 DC-DC (10.0 mm above the carrier) and 8.70 mm EZO sockets, where the
  Gen 2 datasheet (V 1.6) shows an ADM3260 and no DC-DC module, and 7 mm sockets; both err
  tall. The EZO circuit is not modelled: a board declares the stack in `slice.yaml`
  `hardware.heights` (about 18.4 mm by the datasheets, 20.4 mm worst case).
- `M8S-04PFFR-SF8001` (Amphenol LTW M8, A-coded 4-pin female receptacle, metal shield and
  ground strap, right-angle PCB, panel nut; IP68 unmated) in `KMLib_Connectors`, with its
  footprint and a 3D model. binder 86 6618 1121 00004 (series 718, DIN EN 61076-2-104) has
  the same hole layout and pin numbering and is named in the footprint as a second source.
  Signal holes follow drawing M8S-XXPFFR-SF8001 rev D, sheet 2 (4P layout): 1.3 mm holes,
  pins 1 and 3 3.4 mm apart, pins 2 and 4 2.15 mm apart and 1.95 mm behind them. The two
  ground-strap legs, both pad 5 (the symbol's `SHIELD` pin), go in plated 0.8 x 3.1 mm
  slots with 0.3 mm rings, 12.5 mm apart, long axis along the mating axis, instead of the
  drawing's 3.0 mm holes. Each leg is a forked, barbed 0.30 mm sheet, 2.74 mm long at the
  board top and 3.30 mm across the barbs (measured on LTW's STEP): the slot clears it by
  0.13 mm or more through a 1.6 mm board and squeezes the barbs 0.10 mm per side along the
  slot, where the 3.0 mm hole squeezes them 0.15. The narrow pad lets the sockets sit at
  15.0 mm pitch (14.1 mm minimum at 0.2 mm pad-to-pad); 3.6 mm pads on 3.0 mm holes need
  16.3. The slots sit 0.45 mm behind the pin 1/3 row, the mating face 18.15 mm in front
  of them (-Y) and the axis 6.3 mm above the board, all from LTW's STEP; the drawing gives
  0.5 mm for the first and does not dimension the others. The origin is on the axis over
  the slot line. Courtyard: body + 0.25 mm, stepped out around the slot pads and the rear
  pin pads. The 3D model `Connectors.3dshapes/M8S-04PFFR-SF8001.step` is drawn in FreeCAD
  from those measurements (thread, hexes, housing, strap with its forked legs, pins); LTW's
  STEP carries no licence and is not included. binder does not dimension its shield-plate
  legs; check them against the slot before fitting one.
- `KMLib_Sensors`, a new footprint library, with `MQ-xx_Winsen_6pin`: a generic 6-pin
  Winsen/Hanwei MQ-xx gas sensor. Pads, courtyard and fab are KiCad's stock `Sensor:MQ-6`
  (six 2.0 mm pads, 1.0 mm drill, on a 9.5 mm circle about (3.36, 3.36); 19 mm base).
  Datasheet: https://www.winsen-sensor.com/d/files/semiconductor/mq-6.pdf. Its 3D model
  `Sensors.3dshapes/MQ-xx_Winsen_6pin.step` is built from the Hanwei MQ-4 drawing: a
  19 mm base 5.5 mm high, a mesh cap tapering from 16.4 to 13.2 mm up to 16.0 mm above
  the board, and six 1.0 mm pins 7.0 mm long on the pad centres; bounding box 19.0 x 19.0
  x 23.0 mm (z -7.0 to 16.0). `kmlib.fp-lib-table` lists the new library.
- A 3D model for `1990973` (Phoenix Contact SPT 2,5/ 2-H-5,0) in `KMLib_Connectors`,
  `Connectors.3dshapes/1990973.stp`, the path boards that place it already name (#38).
  It is a plain box built from the Phoenix data sheet: the body 11.4 x 14.4 mm and 13.5 mm
  installed height, on the footprint's body outline (x -2.3 to 9.1, y -10.73 to 3.67 about
  pad 1), and four 0.8 mm square solder pins 2.5 mm long on the pad centres (5.0 mm pitch,
  8.2 mm pin spacing). Its bounding box is 11.4 x 14.4 x 16.0 mm, Phoenix's H of 16 mm
  including the pins. Phoenix's own model, through SamacSys, may not be redistributed.
- `KMLib_Proto:Grid_TH_SquarePad_4x3_2.54mm`, a 4-row by 3-column prototyping grid: the
  `4x4` grid without its +x column, same 1.7 mm square pads, 1.0 mm drills and 2.54 mm
  pitch, pads 1 to 9 where the `4x4` has them and 10 to 12 along the origin row. For a
  board where a fourth column would reach a keep-out.
- `WS2812B_4020_RGB_LED` (Worldsemi WS2812B-4020, side-emitting addressable RGB LED,
  3.98 x 1.7 mm, 2.0 mm high) in `KMLib_IC_Digital`, with its `KMLib_IC_SMD` footprint
  `WS2812B-4020`. Pins follow the Worldsemi sheet (p.2): 1 DIN, 2 VDD, 3 DOUT, 4 VSS,
  not the 5050's order. Pads are 0.42 x 1.3 mm at 0.85 mm pitch (p.2). Neither the
  English nor the Chinese sheet dimensions the pad row from the emitting face; both p.2
  drawings scale to 0.81 to 2.11 mm behind it. The origin is the body centre, 0.85 mm
  behind the emitting face; at rotation 0 the face points +x and pin 1 is toward +y. OPSCO
  SK6812SIDE-A has the same pin order but does not fit this land: its recommended pads
  (SK6812SIDE-A-012 Rev B2, section 6) are 0.45 to 0.7 mm wide on uneven centres, 0.02 to
  0.34 mm from these. The 3D model `IC_SMD.3dshapes/WS2812B-4020.step` is a plain box:
  the body 1.7 x 3.98 mm and 2.0 mm high (G, the emitting face's short side in the p.2
  front view, so height above the board for this side-emitting part), x -0.85 to +0.85
  about the origin, and four 0.3 x 0.1 mm lead tabs on the pad centres, 0.15 mm out of
  the back face.
- `SK6812SIDE-A_RGB_LED` (OPSCO SK6812SIDE-A, side-emitting addressable RGB LED, 4.0 x
  1.6 mm, 2.0 mm high, VDD 3.7 to 5.5 V) in `KMLib_IC_Digital`, the second source for
  `WS2812B_4020_RGB_LED`, with its own `KMLib_IC_SMD` footprint `SK6812SIDE-A`. Pins
  follow SK6812SIDE-A-012 Rev B2 section 5: 1 DIN, 2 VDD, 3 DOUT, 4 GND. Pads follow the
  section 6 recommended land: 1.2 mm long; 0.55, 0.7, 0.45 and 0.55 mm wide, with 0.5,
  0.45 and 0.5 mm gaps, and a wing on pins 1 and 4 that widens each to 1.0 mm. The land
  is 4.6 mm long against the WS2812B-4020's 3.0 mm, so the courtyard is 5.1 mm along the
  edge, not 4.5 mm. The emitting face sits at x +0.85, as on `WS2812B-4020`, so either
  part goes at the same position with the face in the same place; the 1.6 mm body puts
  the origin 0.05 mm behind its centre. No 3D model yet.
- `BQ7791501PWR_Battery_Protector` (TI BQ77915, 3- to 5-series Li-ion primary protector
  with low-side CHG/DSG drivers and cell balancing; the 01 variant trips OV at 4.25 V and
  UV at 2.8 V) in `KMLib_IC_Power`, for the Slice_SOLR cell protection. Pins follow TI
  SLUSCU0L Table 7-1, in package order. The footprint is KiCad's stock
  `TSSOP-24_4.4x7.8mm_P0.65mm`: 1.475 x 0.4 mm pads on 5.725 mm centres, against TI's
  PW0024A example of 1.5 x 0.45 mm on 5.8 mm (SLUSCU0L p.54), which TI notes IPC-7351
  may vary.
- `R_1206_Vishay_WSLP_6mR-50mR` and `R_1206_Vishay_WSLP_2mR-5m9R` in `KMLib_Passives_SMD`:
  Vishay WSLP1206 Power Metal Strip current-sense land patterns. Vishay recommends
  different pads by resistance (doc 30122, Dimensions table): 1.65 x 1.93 mm pads 1.80 mm
  apart for 6-50 mOhm, 1.78 x 1.93 mm pads 1.55 mm apart for 2-5.9 mOhm. KiCad's stock
  1206 pads are 1.125 x 1.75 mm. Body, fab outline and 3D model are the stock 1206's.
- `L_Radial_D27.9mm_P19.56mm_Bourns_1130` in `KMLib_Passives_THT`: Bourns 1130 series
  radial high-current choke, for the parts with lead spacing C = 0.77 in (19.558 mm),
  1130-151K to 1130-821K. From the Bourns 1130 data sheet (REV. 05/08, p. 1, outline
  drawing and table): body 1.1 in (27.94 mm) max across, 0.84 in (21.34 mm) high; lead
  diameter D 0.032 to 0.045 in over those parts, 0.040 in (1.02 mm) on 1130-221K. Drill
  1.4 mm on 3.6 mm pads; body outline on F.Fab at the 27.94 mm diameter, F.SilkS 0.11 mm
  outside it, round courtyard 0.28 mm outside it. KiCad's nearest stock footprint,
  `L_Radial_D27.9mm_P19.05mm_Vishay_IHB-3`, is 0.51 mm short. No 3D model yet.
- `1990973` (Phoenix Contact SPT 2,5/ 2-H-5,0, 2-position push-in terminal block, 5 mm
  pitch, 24 A, horizontal wire entry) in `KMLib_Connectors`, with its footprint. Same
  geometry as `1751066`, one position wider: body 11.4 x 14.4 mm, two 1.2 mm solder pins
  per potential 8.2 mm apart, both numbered with their potential (pads 1, 1, 2, 2). The
  symbol has one pin per potential.
- `PCIE-036-02-X-D-TH` (Samtec PCI Express x1 edge-card socket, 36 positions, 1.00 mm
  pitch, vertical, through-hole) in `KMLib_Connectors`, with its footprint
  `SAMTEC_PCIE-036-02-X-D-TH`. Slice_STPC referenced both but neither was in the library.
  Holes, rows and the two Ø2.35 mm peg holes follow Samtec's recommended PCB layout,
  Rev F; no 3D model yet.
- `1985218` (Phoenix Contact PTSA 1,5/ 4-3,5-Z, 4-position push-in terminal block, 3.5 mm
  pitch, zig-zag pins) in `KMLib_Connectors`, with its footprint. Pin positions follow the
  Phoenix drill plan; no 3D model yet.
- `G3VM-61VY4` (Omron MOS FET relay, 60 V, 700 mA AC peak/DC, 0.3 Ω max, 1 mA trigger) in
  `KMLib_Electromechanical`, with a `KMLib_Relays` footprint on Omron's recommended pads
  (K347-E1). It replaces the CPC1002N, which Littelfuse marks Not For New Designs.
- `TPS26630PWP_eFuse` (TI TPS26630, 60 V, 6 A industrial eFuse: adjustable OVP cutoff and
  UVLO, active current limit, reverse polarity with an external N-FET) in `KMLib_IC_Power`.
  Pins follow TI SLVSE94G Table 5-1; the footprint is KiCad's stock HTSSOP-20 PowerPAD
  matching TI's PWP0020T land pattern (3.4 x 6.5 mm pad, 2.96 x 2.96 mm mask opening).
- `scripts/lint_lib.py` — static checks over `kmlib-local/`: dead 3D-model paths,
  symbol Footprints with no library prefix or naming a footprint that does not exist,
  footprint name differing from file name (errors); `unspecified` pins, non-URL
  datasheets, empty Footprints (warnings).
- `scripts/check_parse.py` — loads every first-party library through `kicad-cli`.
- `scripts/gen_lib_tables.py --check` — exits non-zero when the committed tables are
  stale.
- `.github/workflows/lint.yml` — runs all three on every pull request, the parse step in
  the fleet's pinned KiCad 10 image.
- `PDS1040-13` (40 V 10 A Schottky, PowerDI 5) and `ZLLS350TA` (40 V 380 mA Schottky,
  SOD-523) in `KMLib_Discrete_Semiconductors`, with `POWERDI5_DIO` and `DIODE_SOD-523_DIO`
  footprints (and `-L`/`-M` variants) and 3D models.
- `SI7288DP-T1-GE3` (dual N-channel 40 V MOSFET) in `KMLib_Discrete_Semiconductors`, with
  `POWERPAK_SO-8_DUAL_VIS` footprint (and `-L`/`-M` variants) and 3D model. Replaces the
  Slice_SOLR rescue symbol, which still carried the AO4882 value, datasheet and SOIC-8
  footprint it had been cloned from.
- `LTC4311ISC6-TRMPBF` (I2C accelerator) — symbol, `SOT-6_SC_LIT` footprint and its
  variants, and 3D model.

### Changed

- README and `LICENSE-kicad-footprints.md`: 22 footprints in `kmlib-local/` are modified copies of
  KiCad's and stay under CC-BY-SA 4.0 with KiCad's exception for designs. The README said CC0 for
  all but `vendor/`. It names each one, its source and what changed. The licence text is the one that
  comes with KiCad's footprint library.
- `TPS26630PWP_eFuse` in `KMLib_IC_Power` is now `TPS26631PWP_eFuse`: TI makes the TPS26630
  only in the 24-pin VQFN, and the 20-pin HTSSOP with adjustable OVP is the TPS26631
  (SLVSE94G, table 5-1). Pins, footprint and graphics are unchanged. Slice_STPC uses the
  symbol and moves to the new name on its own. (#49)
- 36 prototyping lands in `KMLib_Proto` carry `exclude_from_pos_files`. They have nothing to
  place, and KiBot cannot filter a footprint whose reference is blank or has no number, so
  they went into JLC's placement file: Slice_PRTO_SMT_S2L had 39 there. The seven that take
  a connector, card socket, header or button keep their attributes.
- `KMLib_Mounting:Thermal_Pad` is excluded from position files and the BOM: it is a copper
  heatsink land with no part placed on it or bought for it, so pick-and-place, the BOM and
  the case build's part-height check skip it. A board's HS1 symbol needs the same two flags,
  or Update PCB from Schematic resets them.
- `SparkFun-KiCad-Libraries` synced `2423e36a` → `5741e46f` (44 upstream commits): symbols
  reformatted for KiCad 10, MicroMod moved out of its own symbol library (the
  `SparkFun-MicroMod` nickname is gone from `kmlib.sym-lib-table`; no board used it),
  new M.2-E MicroMod footprints, `LBEE5KL1YN`, an 0402 coil, and `User.1` milling
  outlines moved to `F.Fab`/`User.2`. Of the symbols and footprints the fleet uses
  (`WS2812B_5050`, `LED`, `ThingPlus_With_Connectors`, `LED_0603_1608Metric`,
  `OSHW_Logo_5mm`), none changed.
- The Atlas Scientific Electrically Isolated EZO Carrier Board Gen 2 is now a mount, not
  a connector. `KMLib_Connectors:Hole_Mounted_Conn_01x05_Female` and its footprint
  `Hole_Mounted_24mmx34mm_PinHeader_1x05_P2.54mm_Vertical` are replaced by the pinless
  symbol `KMLib_Sensors:Atlas_EZO_Carrier_Gen2_Mount` (reference `A`, not in the BOM) and
  the footprint `KMLib_Boards_Modules:Atlas_EZO_Carrier_Gen2_Mount`; the old names are
  gone. The carrier is screwed flat on its standoffs, and its right-angle header connects
  by its own 5-wire Dupont cable, so nothing on the host sits under it. Put the five
  signals on a stock 1x05 2.54 mm male header (`Conn_01x05_Pin`) beside the carrier's
  pin edge. The old footprint also did not match the carrier: its four 4.0 mm holes
  formed a skewed 33.96-33.99 x 24.65-24.81 mm quadrilateral. The new one, measured
  from Atlas's STEP model, has four 3.2 mm NPTH on the carrier's 24.00 x 34.00 mm
  rectangle (3.0 mm holes on the carrier, #4-40 hardware), with the origin at the
  rectangle's centre. Fab and silk draw the 32 x 42 mm board, and fab also draws the
  SMA overhang (-x) and the right-angle pin overhang (+x, VCC end marked). The courtyard
  covers the board and both overhangs, with screw-head circles on `B.CrtYd`. The 3D
  model moved to `Boards_Modules.3dshapes` and lands its holes on the NPTH. Only
  Slice_PHDO (an unpublished branch, J3/J4, no layout yet) used the old parts.

### Fixed

- Three footprints have wider holes: JLC's plated holes can come out 0.08 mm small
  (jlcpcb.com/capabilities/pcb-capabilities, read 2026-12-24), and their pins then do not go in or
  barely do. Positions and pad numbers are unchanged.
  - `03154311010` in `KMLib_Connectors`: pads 1 and G1 from 0.9 to 1.0 mm holes and from 1.4 to 1.5 mm
    pads, a 0.25 mm ring, 1.04 mm between them. Amphenol's drawing 31-5431-1010 rev E asks for 0.9 mm;
    1.0 mm is on purpose, because a 0.9 mm hole can be 0.82 mm. The signal pin, on pad 1, is 0.76 mm
    round in the drawing, 0.86 mm at its general tolerance of 0.1 mm. In the 3D model it is flat, 0.356 x
    0.762 mm, 0.84 mm across the corners. The ground pin, on G1, is 0.72 mm in both. Slice_AQDO,
    Slice_AQEC, Slice_AQOR and Slice_AQPH use it.
    The 3D model is not an exact copy of the 1010: its two pins come down 13.55 mm behind the posts, where
    the drawing and the footprint have 5.08 mm, and its posts are round, not forked. Its body, thread and
    front face are where the drawing puts them, within 0.4 mm, and the back of the body within 1.1 mm. I keep
    it, with its offset, because the case takes the panel notch's height from it.
  - `1990973` in `KMLib_Connectors`: holes from 1.2 to 1.3 mm. Phoenix gives 1.2 mm for the hole and no
    pin size. With 0.8 mm square pins, as our 3D model draws them, the corners are 1.13 mm apart and a
    1.2 mm hole can be 1.12 mm. The pads stay 2.4 mm, a 0.55 mm ring. Slice_HEAT, Slice_IOCT,
    Slice_RLHT and Slice_VCAC use it.
  - `MQ-xx_Winsen_6pin` in `KMLib_Sensors`: holes from 1.0 to 1.2 mm, for the 1.0 mm round pins of our
    3D model. The pads stay 2.0 mm, a 0.40 mm ring. Slice_IAQM uses it.
- Four footprints had plated part holes with an annular ring under 0.18 mm, the least JLC makes on two
  layers with 1 oz copper; it recommends 0.25 mm (jlcpcb.com/capabilities/pcb-capabilities, read
  2026-12-24). Holes, positions and pad numbers are unchanged.
  - `SAMTEC_SSQ-115-03-T-S` in `KMLib_Connectors`: pads 1.37 to 1.7 mm, ring 0.175 to 0.34 mm, 0.84 mm
    between pads. can-nano-shield and can-nano-shield-fieldbus use it.
  - `SSOP_0.65mm_TH_AnnularPad` in `KMLib_Proto`: holes 1 to 4 from 1.3 x 1.9 to 1.4 x 1.9 mm, ring 0.15
    to 0.20 mm, as holes 5 to 8 already had. Slice_PRTO_SMT_S2L's tracks run 0.23 mm from them, so
    they are not wider. That board and protokit's project-board-olimex-smt use it.
  - `25015504-RJ45` in `KMLib_Connectors`: the two shell slots from 0.8 to 1.0 mm wide, ring 0.15 to
    0.25 mm. I found no board that uses it.
  - `tht-0.8-thin-bottom` in `KMLib_Proto_Decorators`: the back pad from 1.1 to 1.3 mm, ring 0.15 to
    0.25 mm. I found no board that uses it.
- `DWV0008A` and `RDN0011A-MFG` in `KMLib_IC_SMD` printed the texts "Designator170" and
  "Designator46" on the silkscreen, left over from their import. The texts are gone.
- Pin 1 and polarity marks in five more footprints and their variants. No pads change.
  - `CD4060BM`, `CP_16_19_ADI` and their `-L` and `-M` variants: the black square beside pin 10 is
    gone. Their `*` at pin 1 stays.
  - `QFN-24_ALM`: a triangle beside pin 1. It had no mark on the silkscreen.
  - `Atlas_OEM`: a triangle beside pin 1 (P1), outside the module. A module also fits turned by 180°.
  - `CP_Radial_D8.0mm_P3.50mm_Horizontal`: a second `+` beside the + pad. The first one is under the
    capacitor's body once it lies down.
- `RS_20_ADI`, `RS_20_ADI-L` and `RS_20_ADI-M` in `KMLib_IC_SMD`: black silkscreen squares stood
  beside pins 10 and 20, as Ultra Librarian marks every tenth pin, and pin 1 had only a small `*`.
  The squares are gone, and a filled triangle above pin 1 replaces the `*`. Pads, courtyard and
  fabrication layer are unchanged. Pin 1 is the top left pin with the notch up, as in Figure 3 of
  the ADuM5010 datasheet (Rev. C).
- 251 pads in 17 `KMLib_Proto` footprints listed `F.SilkS` among their layers, which prints
  each pad's own shape in silkscreen: `0805_Compact_TH_SquarePad`,
  `1206_HandSolder_Dual_TH_AnnularPad`, `Grid_TH_SquarePad_4x3_2.54mm`,
  `Grid_TH_SquarePad_4x4_2.54mm`, `Grid_TH_SquarePad_5x4_2.54mm`, `Hole_TH_2.0mm_Pad3.0mm`,
  `JTAG_Connector_2x5`, `Mini-B_USB_NOSILK`, `Pad_TH_2.0mm_Square_Drill0.9mm`,
  `SD_Card_Socket_TFC-WPAPR-08_TH_AnnularPad`, `SOIC_1.27mm_TH_AnnularPad`,
  `SOT-23-6_TH_AnnularPad`, `SOT89-3_TH_AnnularPad`, `SSOP_0.65mm_TH_AnnularPad`,
  `Tactile_Button_TH_AnnularPad`, `TQFP_0.50mm_32-100_TH_AnnularPad` and
  `UEXT-M_Connector_2x5`. A plot that subtracts the mask from silkscreen, as protokit's fab
  outputs do, clips that shape away at the pad's own mask opening; a plot that does not
  prints it. KiCad's DRC reports every such pad as `silk_over_copper` on a board with a
  solder mask minimum web: 905 on protokit's project-board-olimex-smt, above DRC's limit
  of 199 a type, so a real silkscreen fault could not show (feastorg/protokit#92). Those
  pads are now on `*.Cu` and `*.Mask` only.
- `Matrix_PadBetween_Spiked` and `Matrix_CenterPad_Spiked` in `KMLib_Proto`: each was one SMD
  pad on `*.Cu`, copper on both faces with no hole, which KiCad's DRC flags on every copy as
  `padstack` ("SMD pad has copper on both sides of the board"). protokit's two-sided matrix
  boards place 437 to 1213 of them, so the warning sat at DRC's limit of 199 a type and a
  real padstack fault could not show (feastorg/protokit#92). Each is now two pads numbered
  "1", one on F.Cu and F.Mask and one on B.Cu and B.Mask, with the same shape. The copper,
  mask and paste a board plots are unchanged. One behaviour changes: with a net on the pads,
  KiCad now reports the two faces as unconnected, which is right, as there is no hole to join
  them; the old `*.Cu` pad joined them. protokit's boards have no nets, so it does not arise
  there.
- `1439890` (Phoenix Contact M12 contact carrier) in `KMLib_Connectors`: the 3D model
  offset was (-2.21, -7.26, 8.96) and is now (-1.77, -7.57, 8.5) (#25). The model's pins
  sit at x ±1.768 and y -7.57 / -5.03 / -10.11 and its seating face at z 8.5, so the pins
  now land on pads 1 to 5 and the body sits on the board, not 0.46 mm above it. Phoenix's
  current STEP agrees within 0.03 mm.
- `CUI_SJ-3524-SMT` in `KMLib_Connectors`: the courtyard ended at x 11.25 but pad 4
  reaches x 13.6. Its right edge is now at x 13.85 (#25).
- `1990106` in `KMLib_Connectors`: the symbol Datasheet pointed at a third-party copy; it
  is now https://www.phoenixcontact.com/us/products/1990106 (#25).
- `PCC-SMP-V-K_Board_Thermocouple` in `KMLib_Connectors`: MANUFACTURER and Datasheet
  were blank. They are now "Omega" and https://assets.omega.com/spec/PCC-OST-SMP_spec.pdf,
  and the Description notes that the orderable part number carries a pack-size suffix
  (-5, -50 or -100) (#25).
- `KMLib_Proto:1206_HandSolder_Dual_TH_AnnularPad`: the description read "Resistor SMD
  0805, hand soldering" and the tags "resistor 0805". The pads and the 3D model are for
  a 1206; the description now names the 1206 land and the through-hole annular pads
  (#39).
- `1751066` (Phoenix Contact SPT 2,5/ 1-H-5,0) in `KMLib_Connectors`: the two solder pins
  of the one potential were pads 1 and 2, so a board had to join them itself or leave one
  with no net. Both are pad 1 now, as on `1990973` (pads 1, 1, 2, 2), and the symbol has
  one pin. The symbol's Height reads 16 mm (Phoenix: H 16, L 14.4; it read 14.4), and its
  Datasheet is the same Phoenix page as the footprint's. Its Description read "Linear
  double pinning", "2.5 mm?" and "0 ?"; it now follows Phoenix's catalog text (data sheet
  p. 1): "Linear pinning", "2.5 mm2", "0 deg", and "number of solder pins per potential:
  2". The symbol body is one pin high (y +2.54 to -2.54), not two.
- `03154311010` (Amphenol 031-5431-1010, BNC right-angle jack, isolated) in
  `KMLib_Connectors`: fork-pin hole MH2 sat at x -7.62, so the two Ø2 holes were 12.7 mm
  apart; Amphenol drawing 31-5431-1010 rev E puts them 10.16 mm apart, ±5.08 mm about the
  signal pin. MH2 is now at (-5.08, -5.08). The body outline, courtyard, reference text
  and 3D model were also centred 1.27-1.5 mm towards the ground pin; the drawing's 14.5 mm
  body is symmetric about the signal pin, and they now are too. Pads 1, G1 and MH1 are
  unchanged. The threaded neck on F.Fab is now 12.7 mm across (1/2"-28 UNEF), not 10.
- `POWERPAK_SO-8_DUAL_VIS` (SI7288DP) in `KMLib_IC_SMD`: the two drain paddles were
  net-less `fp_poly` copper, not pads, so a placed part showed shorting, clearance and
  solder-mask-bridge errors against its own drain pins and the paddles could take no net.
  Rebuilt from KiCad's stock `PowerPAK_SO-8_Dual` with Vishay's numbering (1 S1, 2 G1,
  3 S2, 4 G2, 5-6 D2, 7-8 D1; the D1 paddle is pad 7, the D2 paddle pad 6) and Vishay's
  2024 land pattern (doc 72600 Rev A): paddles 3.81 x 1.625 mm, 0.66 mm apart, where the
  stock footprint has 1.65 mm and 0.61 mm.
- `BQ24650RVAT_Charger_Controller` in `KMLib_IC_Power` now uses KiCad's stock
  `Texas_RVA_VQFN-16-1EP_3.5x3.5mm_P0.5mm_EP2.14x2.14mm_ThermalVias`. The KMLib
  `RVA16_2P14X2P14` put thermal pad 17 on F.Cu alone (no mask opening, no paste: the pad
  could not be soldered), named its four vias `V` so they took no net, and typed an
  SMD footprint with through-hole pads.

- `1751066` (Phoenix Contact SPT 2,5/ 1-H-5,0) in `KMLib_Connectors`: the body outline was
  4.1 x 14.4 mm and sat 0.7 mm towards the wire entry; the part is 6.4 x 14.4 mm. Body,
  silk and courtyard now follow Phoenix's 3D model: the two solder pins of the potential
  on the body's long axis, 2.3 mm from one side, the wire-entry face 3.67 mm in front of
  pad 1 and the back face 2.53 mm behind pad 2. Holes are 1.2 mm (Phoenix's figure, was
  1.1) on 2.4 mm pads. The 3D model now lands its pins on the pad centres. Pad numbers
  and positions are unchanged.
- `Atlas_OEM` in `KMLib_Boards_Modules`: P6, P7, P8 and P11 sat 0.01-0.1 mm off the
  module's 0 / 12 mm pad columns (P6 at x -0.01, P7/P8 at 12.1, P11 at 11.9). They are on
  the grid now. 10-pin pH/EC/ORP modules sit on P1-P5 and P8-P12. The 12-pin RTD OEM does
  not fit: its pad columns are 11 mm apart, not 12.
- `Atlas_OEM` in `KMLib_Boards_Modules`: the module outline on F.SilkS ran through the
  centre of all 12 castellated pads. The outline is now on F.Fab, and a silk rectangle
  sits outside the pads (0.147 mm or more from every pad). On Slice_AOEM's four modules
  this clears all 48 silk_over_copper warnings and adds no other silkscreen or clearance
  violation.
- `Thermal_Pad` in `KMLib_Mounting` no longer has F.Paste. It is the BREAD slices'
  unsoldered heat-spreading pad opposite the buck regulator, with open GND vias in it; a
  stencil would have printed paste over the whole 12 x 12 mm pad, and paste over open vias
  wicks away in reflow.
- `5025700893` (Molex 502570-0893 microSD) in `KMLib_Connectors` now carries the three
  pattern-prohibition areas from Molex drawing SD-502570-001 rev A, sheet 2, as F.Cu
  keepouts (no tracks, vias or pour). Pads are unchanged; they already match that drawing.
- `SOIC_05WU-7_DIO`: the pin-1 `*` was drawn twice on F.SilkS and twice on F.Fab, as
  identical texts at the same position. One of each remains.
- 21 generated footprints drew the pin-1 `*` twice on F.SilkS and twice on F.Fab, as
  identical texts at the same position. One of each remains. In `KMLib_IC_SMD`: CD4060BM,
  CD4060-L/-M, CP_16_19_ADI, DGN8_1P89X1P57, DIODE_SOD-523_DIO, RS_20_ADI and
  SOT-6_SC_LIT with their `-L`/`-M` variants, and `SOIC_05WU-7_DIO-L`/`-M` (20); in
  `KMLib_Switches`: `SW_Slide-CK-1101M2S3CQE2`.
- `1217861-1_Tab`: both pins were `unspecified`, so every connection to the tab raised a
  `pin_to_pin` ERC warning. Now `passive`.
- 17 footprint `(model ...)` paths that resolved nowhere — KiCad 5 library names
  (`Housings_QFP.3dshapes/…`, `Pin_Headers.3dshapes/…`), `${KIPRJMOD}`-relative paths, and
  `${KICAD9_3DMODEL_DIR}` — now point at the equivalent KiCad 10 stock models via
  `${KICAD10_3DMODEL_DIR}`.
- Six symbol Footprints that could never resolve: `NTGS4111PT1G`, the two Phoenix PTSA
  terminals (no library prefix), the Wago 2606 and both Keystone test points (wrong
  footprint name).
- `KMLib_Aesthetic/BREAD_logo_v1.kicad_mod` declared itself `LOGO`; KiCad keys
  footprints by the name inside the file.
- `ADUM5010ARSZ-RL7_Isolated_DC-DC`: the GNDP and GNDISO pins were `power_out`, so tying
  a side's grounds together raised `pin_to_pin` ERC errors, and VISO was `unspecified`,
  so nothing drove the isolated supply. Grounds are now `power_in` and VISO `power_out`.
- `TQFP_0.50mm_32-100_TH_AnnularPad` in `KMLib_Proto`: the twelve corner through-hole pads
  (101-112) were 1.7 mm on 1.0 mm drills, 1.796 mm apart along each diagonal, so
  neighbouring pads stood 0.096 mm apart. They are 1.5 mm now, 0.296 mm apart with a
  0.25 mm annular ring. Drills and positions are unchanged. On protokit's
  project-board-olimex-smt (feastorg/protokit#46), DRC (KiCad 10.0.8) no longer reports the
  8 clearance and 8 solder-mask-bridge errors between corner pads, nor 28 silk_overlap
  warnings where those pads, which carry F.SilkS, met the board's silk lines.
- `SD_Card_Socket_TFC-WPAPR-08_TH_AnnularPad` in `KMLib_Proto`: the socket's two
  locating-peg holes were plated pads numbered 0, 1.0 mm pads on 1.0 mm drills, so they had
  no annular ring. They are unplated (`np_thru_hole`) now, unnumbered and on `*.Cu` and
  `*.Mask` only, as KiCad's NPTH pads are, at the same positions with the same 1.0 mm drill
  and mask opening. A board's drill output moves the two holes from the plated file to the
  unplated one, and F.Silkscreen loses the two 1.0 mm discs the pads printed over the
  holes. On project-board-olimex-smt this clears 2 annular_width errors, 2 padstack
  warnings and 4 silk_overlap warnings.
- `OrthogonalBus_Node_ProtoPlus` in `KMLib_Proto`: the solder-jumper tab on each face
  overlaps the hole's ring, but had no pad number, so KiCad treated it as copper apart from
  the ring it is joined to. Both tabs are pad 1 now, the hole's number. On protokit's
  protoplus (feastorg/protokit#48), DRC (KiCad 10.0.8) no longer reports a tab-to-ring
  clearance error (actual 0.0 mm) or solder-mask bridge on each face of each node, an
  estimated 236 of each on its 118 nodes (2 per node, as measured on a 23-node copy; the
  full board stops reporting at 499 and 199), nor any of the hole_clearance errors (about
  145, varying between runs) that KiCad reports for the same pairs when clearance is
  capped. Copper and mask are unchanged.
- `OrthogonalBus_Node_ProtoPlus` in `KMLib_Proto`: the solder-jumper gap between each tab
  and its bus strip was 0.1 mm, and so was the mask web between their openings. JLCPCB's
  minimum mask web on black or white mask is 0.13 mm (jlcpcb.com/capabilities/
  pcb-capabilities, read 2026-12-21), so on those colours the web would be dropped. The
  bus strips moved 0.05 mm away from the hole, both copies of each: pad 2 (F.Cu) from x 1.2
  to 1.25, pad 3 (B.Cu) from y -1.2 to -1.25. The tab-to-strip gap and its mask web are
  0.15 mm, ring to strip 0.188 mm (was 0.138), and strip to the next node's ring 0.228 mm
  (was 0.278); on protokit's protoplus, 5 node pairs on its top row, placed at 2.535 mm
  pitch, read 0.223 mm. Tabs, hole and pad sizes are unchanged, and the strips still abut
  their neighbours' strips (feastorg/protokit#48).
- `SOIC_1.27mm_6Pad_SMD` in `KMLib_Proto`: the six pads were 0.6858 x 3.6 mm, running from
  2.01 to 5.61 mm off centre, and on protokit's project-board-grid-smt each outer end stood
  0.2396 mm from the 1.0 mm grid pad in line with it, under that board's 0.254 mm netclass.
  They are 3.5 mm long now, centred at y ±3.76 (was ±3.81): the inner (heel) end stays at
  2.01 mm, the outer (toe) end moves in to 5.51 mm, and the gap to the grid pad is
  0.3396 mm. Copper, mask and paste openings each lose 0.1 mm at the toe. The heel is
  unchanged. By JEDEC MS-012 (lead tip 2.90 to 3.10 mm off centre, foot 0.40 to 1.27 mm)
  the land reaches about 2.4 mm past the lead tip and covers typical feet (about 0.6 to
  0.8 mm) with about 0.2 mm for a heel fillet, but falls short of the heel of the longest
  feet, which reaches in to about 1.63 mm; KiCad's `SOIC-8_3.9x4.9mm_P1.27mm` land runs
  from 1.50 to 3.45 mm. Keeping the heel at 2.01 mm is a design choice, not a clearance
  limit: it keeps the lands of the `SOT-23_6Pad_SMD` site that grid-smt places on the same
  centre, which end 1.70 mm off centre, separate from the SOIC strips. The silkscreen
  outline was a 3.81 x 5.08 mm box (0.2 mm lines) drawn across all six pads, and copies
  placed 3.81 mm apart overlapped it. It is now a site marker between the pad rows,
  3.45 x 3.86 mm over its 0.15 mm lines, smaller than a 3.9 mm SOIC body, so a placed part
  covers it. It is open at the middle of each side so a reference text there does not
  cross it, and has a 0.3 mm chamfer at pin 1. It stands 0.08 mm from the pads' inner
  ends, which passes on grid-smt only because that board's minimum silk clearance is 0; a
  fab may clip it. On project-board-grid-smt (feastorg/protokit#45),
  DRC (KiCad 10.0.8) no longer reports the 72 clearance errors, 168 silk_over_copper
  warnings and 199 (its cap) silk_overlap warnings these copies caused.

### Removed

- `RVA16_2P14X2P14`, `POWERPAK_SO-8_DUAL_VIS-L`, `POWERPAK_SO-8_DUAL_VIS-M` and their
  models `BQ24650RVAT.stp`, `POWERPAK_SO-8_DUAL_VIS.step` from `KMLib_IC_SMD`: superseded
  above, and no symbol or board in the fleet used the density variants.
- **Git LFS.** `.gitattributes` tracked `*.step` and `*.stl` through LFS, but only 14 files
  (22.6 MB) were ever stored that way — `*.stp` and `*.wrl` were not tracked, and neither
  were the vendored 3D models. Any clone without `git-lfs` installed silently received
  132-byte pointer files instead of models, and KiCad reported nothing: the 3D viewer simply
  showed no model.

  The 14 objects have been fetched from LFS storage and committed as ordinary files. At
  22.6 MB, LFS offered no benefit and cost a hard dependency on every clone and CI job.

### Added

- `CHANGELOG.md`.

### Changed

- Documentation updated for KiCad 10, the committed library tables, and vendoring.
  `KMLIB_LOCAL` is documented as `${KICAD_MASTER_LIB}/kmlib-local` with a forward slash;
  the backslash previously given does not resolve on Linux or macOS, and KiCad reports no
  error when it fails — 3D models simply do not appear.

---

## 2026-07-12

### Changed

- Vendored upstream libraries synced ([#4]):
  - `SparkFun-KiCad-Libraries` `42e5152f` → `2423e36a` (123 commits)
  - `OPL_Kicad_Library` `d3392376` → `b0035c51` (6 commits)

  No board's library resolution changed. Of the footprints in use, only `Standoff` and
  `Jumper_2_NC_Trace` changed, and both retain identical pad geometry.

---

## 2026-07-11 — vendoring and library tables ([#1])

### Added

- `kmlib.fp-lib-table`, `kmlib.sym-lib-table`, `kmlib.design-block-lib-table` — committed
  library tables registering all 51 footprint, 46 symbol and 10 design-block libraries via
  `${KICAD_MASTER_LIB}`. A clean clone now resolves every library without per-machine KiCad
  configuration.
- `scripts/gen_lib_tables.py` — regenerates the tables from what is on disk.
- `scripts/vendor_sync.py` — re-vendors an upstream library via a three-way merge, so local
  modifications survive an upstream sync.
- `scripts/check_drift.py` and a daily `upstream-drift` workflow — opens a tracking issue
  when an upstream moves past its pin. Nothing syncs automatically.
- `vendor.yaml` — manifest of upstream URL, tracked ref, pinned commit and licence for each
  vendored library.
- `KMLib_Connectors:BREAD_Slice_Bus_10Pin` — the BREAD slice-bus connector footprint.

### Changed

- Upstream libraries (SparkFun, Seeed OPL, DigiKey, Arduino) are **vendored** under
  `vendor/` instead of tracked as git submodules.
- Names no longer contain spaces (`Thermal Pad` → `Thermal_Pad`, and similar), since names
  appear verbatim in `lib_id` strings and on command lines.

### Fixed

- `LMD18200TNOPB`: 3D model path pointed outside `3dmodels/IC_THT.3dshapes/`.

---

## 2026-04 — organisation

### Changed

- Org rename: `FEASTorg` → `feastorg`.

---

## 2026-01 — reorganisation

### Changed

- Symbols, footprints and 3D models reorganised into categorised `KMLib_*` libraries.
- Prototyping footprints renamed and grouped.

---

## 2025-04 — 3D models

### Added

- 3D models for KMLib parts, stored via Git LFS (since removed — see [Unreleased]).
- Design blocks (`kmlib-local/blocks/`), migrated from the archived
  `KiCad-Hierarchical-Designs` repository.
- GitHub Pages documentation.

---

## 2024-05 — initial

### Added

- Initial library: FEAST symbols and footprints, with upstream vendor libraries as git
  submodules.

[#1]: https://github.com/feastorg/KiCad-Master-Lib/pull/1
[#4]: https://github.com/feastorg/KiCad-Master-Lib/pull/4
