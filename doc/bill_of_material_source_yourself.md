# Bill of materials — source it yourself

Everything you need to build the Polysim Base, grip and bracket without the kit. Back to the [manual](MANUAL.md).

> 📦 **Rather skip the sourcing?** The kit contains every part except the FDM prints. The boards come already programmed and the silicone boot is included.
>
> <a href="https://polysim.fr/products/polysim-base"><img src="images/buy-kit.svg" alt="Buy the Polysim Base kit on polysim.fr" width="236"></a>

## 1. Manufactured parts

|   | Part | Qty | Process | Source file |
|:-:|---|---|---|---|
| <img src="images/bom/base_plates.png" width="64" alt=""> | Base plates (left and right side plates, 2× cam plate, large, small, top, bottom and dummy plates) | 9 | Laser cutting, **5 mm stainless steel** | `hardware/DXF/Base plates/LASER - Export INOX 5mm.dxf` |
| <img src="images/bom/main_shaft.png" width="64" alt=""> | Main shaft (grip mount) | 1 | **MJF / SLS** (PA12) | `hardware/STL/SLS printing for extra strength/SLS_3DPrint - main axis  -0.2mm + 0.1mm mjf.stl` |
| <img src="images/bom/jack_mount.png" width="64" alt=""> | Support (PDF step 0) | 1 | SLS / MJF | `hardware/STL/Base/Others/SLS/fixation_pics.stl` |
| <img src="images/bom/grip_top_plate.png" width="64" alt=""> | Grip top plate | 1 per grip | SLS / MJF (recommended) or FDM | `hardware/STL/SLS printing for extra strength/plate grip.stl` (FDM version: `Grip G1/plate.stl`) |
| <img src="images/bom/base_prints.png" width="64" alt=""> | Base printed parts (housing, supports, brakes, spacers, covers…) | see [manual §4.1](MANUAL.md#41-fdm-printed-parts) | FDM | `hardware/STL/Base/STEP_1` … `STEP_9` |
| <img src="images/bom/grip_prints.png" width="64" alt=""> | Grip printed parts (body, linker, junction, PCB spacer) | see [manual §4.1](MANUAL.md#41-fdm-printed-parts) | FDM | `hardware/STL/Grip G1/` or `Grip G2/` |
| <img src="images/bom/silicone_boot.png" width="64" alt=""> | Silicone boot | 1 | Cast silicone (≈ 30 g) in a printed mould | Mould: `hardware/STEP/Solicon_mold.step` · boot shape: `hardware/STL/Base/Others/Silicon/rubber.stl` |
| <img src="images/bom/bracket_plates.png" width="64" alt=""> | Bracket plates P1 and P2 | 2 | Plasma or laser cutting, **5 mm steel**, then bending | `hardware/DXF/Bracket/PLASMA Export dxf P1 5mm.dxf`, `P2` |
| <img src="images/bom/tube_rod.png" width="64" alt=""> | Steel tube Ø10 mm and steel rod Ø8 mm | 2 + 2 | Cut to length (take the lengths from `Base.step`) | — |
| <img src="images/bom/boards.png" width="64" alt=""> | Electronic boards: base controller, encoder X, encoder Y, grip | 4 | PCB with SMT assembly | Not included in this repository (see [manual §5](MANUAL.md#5-electronics)) |

## 2. Base hardware

These totals add up the kit contents listed step by step on pages 3–4 of the [assembly guide](Polysim_Base_Assembly_Guide.pdf) (steps 0–15). Each step list was checked against `Base.step`, and the screw lengths were measured on the CAD bodies. Screws are DIN 912 socket head cap screws, A2 stainless, unless noted. The visible top-cover, boot-cover and dummy-plate screws are black steel (12.9) in the original build. Fasteners are cheap and usually sold in packs of 50–200, so buy a few spares.

|   | Item | Qty |
|:-:|---|---|
| <img src="images/bom/screw_3_4.png" width="64" alt=""> | M3×4 | 2 |
| <img src="images/bom/screw_3_8.png" width="64" alt=""> | M3×8 | 11 |
| <img src="images/bom/screw_3_10.png" width="64" alt=""> | M3×10 | 1 |
| <img src="images/bom/screw_3_14.png" width="64" alt=""> | M3×14 | 8 |
| <img src="images/bom/screw_4_8_black.png" width="64" alt=""> | M4×8, black (boot cover plate) | 5 |
| <img src="images/bom/screw_4_10.png" width="64" alt=""> | M4×10 | 3 |
| <img src="images/bom/screw_4_12.png" width="64" alt=""> | M4×12 | 1 |
| <img src="images/bom/screw_4_18.png" width="64" alt=""> | M4×18 | 1 |
| <img src="images/bom/screw_4_20_black.png" width="64" alt=""> | M4×20, black (top plate) | 2 |
| <img src="images/bom/screw_4_25.png" width="64" alt=""> | M4×25 | 5 |
| <img src="images/bom/screw_4_25_black.png" width="64" alt=""> | M4×25, black (dummy plate) | 4 |
| <img src="images/bom/screw_4_30.png" width="64" alt=""> | M4×30 | 10 |
| <img src="images/bom/screw_4_30_black.png" width="64" alt=""> | M4×30, black (top plate) | 2 |
| <img src="images/bom/screw_4_60.png" width="64" alt=""> | M4×60 | 2 |
| <img src="images/bom/button_8_90.png" width="64" alt=""> | M8×90 button head screw (ISO 7380, class 10.9) | 4 |
| <img src="images/bom/insert_3.png" width="64" alt=""> | Heat-set insert M3 (Ruthex M3 "short", 4 mm) | 13 |
| <img src="images/bom/insert_4.png" width="64" alt=""> | Heat-set insert M4 (Ruthex M4 "short", 4 mm) | 4 |
| <img src="images/bom/sqnut_3.png" width="64" alt=""> | Square nut M3 | 1 |
| <img src="images/bom/sqnut_4.png" width="64" alt=""> | Square nut M4 (7×7×2.2 mm) | 6 |
| <img src="images/bom/barrel.png" width="64" alt=""> | Barrel nut M4 | 2 |
| <img src="images/bom/washer_3.png" width="64" alt=""> | Nylon washer M3 | 11 |
| <img src="images/bom/washer_4.png" width="64" alt=""> | Nylon washer M4 | 4 |
| <img src="images/bom/washer_4_9.png" width="64" alt=""> | Washer M4, steel (DIN 125, Ø9 mm, one on each centring spring) | 2 |
| <img src="images/bom/ring.png" width="64" alt=""> | Shaft retaining ring Ø8 mm (circlips of the cam barrel nuts, step 1) | 2 |
| <img src="images/bom/brakering.png" width="64" alt=""> | Brake ring, steel tube 17 × 19.3 × 10 mm with an M3 hole (around each bearing lock, steps 4 and 6) | 2 |
| <img src="images/bom/bearing_604.png" width="64" alt=""> | Ball bearing 604ZZ (4×12×4 mm) | 6 |
| <img src="images/bom/bearing_685.png" width="64" alt=""> | Ball bearing 685-2RS (5×11×5 mm) | 2 |
| <img src="images/bom/bearing_688.png" width="64" alt=""> | Ball bearing 688ZZ, thin (8×16×4 mm) | 4 |
| <img src="images/bom/bearing_61803.png" width="64" alt=""> | Ball bearing 61803-2RS (17×26×5 mm): 3 pressed into the side plates and the large plate, 1 loose | 4 |
| <img src="images/bom/spring.png" width="64" alt=""> | Compression spring, Ø12 mm outer diameter (yellow die-spring type) | 2 |
| <img src="images/bom/feltstrip.png" width="64" alt=""> | Felt strip, self-adhesive (brakes) | 2 |
| <img src="images/bom/magnet.png" width="64" alt=""> | Neodymium disc magnet **5×2 mm, diametrically magnetised** | 2 |
| <img src="images/bom/jack_socket.png" width="64" alt=""> | 4-pole jack socket, female (grip connector) | 1 |
| <img src="images/bom/jst_cable.png" width="64" alt=""> | JST PH 4-pin cable (encoder cables) | 3 |
| <img src="images/bom/usb_cable.png" width="64" alt=""> | USB-C to USB-A data cable, 2 m | 1 |

> In the CAD, the names of a few cover screws do not match their length: the bodies named `M4x25` are M4×20 and those named `M4x20` are M4×30. The lengths above are the measured ones. If a count looks wrong during assembly, check `Base.step`.

## 3. Grip hardware (per grip)

|   | Item | Qty |
|:-:|---|---|
| <img src="images/bom/screw_1_6_4.png" width="64" alt=""> | M1.6×4 | 2 |
| <img src="images/bom/screw_3_6.png" width="64" alt=""> | M3×6 | 4 |
| <img src="images/bom/screw_3_8.png" width="64" alt=""> | M3×8 | 2 |
| <img src="images/bom/screw_3_10.png" width="64" alt=""> | M3×10 (PCB mounting) | 2 |
| <img src="images/bom/screw_3_20.png" width="64" alt=""> | M3×20 | 4 |
| <img src="images/bom/insert_3.png" width="64" alt=""> | Heat-set insert M3 (short) | 12 |
| <img src="images/bom/washer_3.png" width="64" alt=""> | Nylon washer M3 | 2 |
| <img src="images/bom/push_button.png" width="64" alt=""> | 16 mm round momentary push button with LED (NO/NC contacts) | 1 |
| <img src="images/bom/mini_stick.png" width="64" alt=""> | Analog mini-stick, console-controller type, 5-pin FPC (0.5 mm pitch) | 1 |
| <img src="images/bom/jack_plug.png" width="64" alt=""> | 4-pole jack plug, male | 1 |
| <img src="images/bom/jst_cable.png" width="64" alt=""> | JST PH 4-pin cable | 1 |
| <img src="images/bom/pcb_grip.png" width="64" alt=""> | Grip PCB | 1 |

## 4. Bracket hardware

|   | Item | Qty |
|:-:|---|---|
| <img src="images/bom/toggle_clamp.png" width="64" alt=""> | Toggle clamp (Bessey STC-IHH25 or equivalent) | 1 |
| <img src="images/bom/screw_6_8_black.png" width="64" alt=""> | M6×8, black | 4 |
| <img src="images/bom/screw_6_12_black.png" width="64" alt=""> | M6×12, black (14 mm maximum) | 2 |
| <img src="images/bom/bracket_plates.png" width="64" alt=""> | Bracket plates P1 and P2 | 2 |

## 5. Extra tools when sourcing yourself

- **Programming:** an ISP programmer (USBasp, or an Arduino Uno as *Arduino as ISP*) with a 6-pin cable, plus the Arduino IDE or PlatformIO. See [manual §6](MANUAL.md#6-programming-the-boards).
- **Silicone boot:** two-part casting silicone, mixing cups and the printed mould. See [manual §4.2](MANUAL.md#42-other-parts).

## 6. Indicative cost

At the author's 2024–2025 bulk purchase prices, the material cost was about **€111 for the base** (including the stainless plates, SLS shaft, bearings and electronic components), **€16 for a grip** (excluding filament) and **€27 for the bracket** (mostly the toggle clamp, excluding the steel plates). A one-off build costs more because of minimum order quantities, shipping and PCB assembly fees.
