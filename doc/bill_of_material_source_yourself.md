# Bill of materials — source it yourself

Everything you need to build the Polysim Base, grip and bracket without the kit. Back to the [manual](MANUAL.md).

> 📦 **Rather skip the sourcing?** The kit contains every part except the FDM prints. The boards come already programmed and the silicone boot is included.
>
> <a href="https://polysim.fr/products/polysim-base"><img src="images/buy-kit.svg" alt="Buy the Polysim Base kit on polysim.fr" width="236" /></a>

## 1. Base

Each table starts with the parts that are made for the project (process in *italics*), then the hardware to buy. The **Buy / files** column links the files to send to the maker (DXF, STL) and the shops used for the original build (Bricovis, Vis-express, Ruthex, 123roulement, Amazon…). On a fastener page with a size list, pick the size (diameter / length) there.

The hardware totals add up the kit contents listed step by step on pages 3–4 of the [assembly guide](Polysim_Base_Assembly_Guide.pdf) (steps 0–15). Each step list was checked against `Base.step`, and the screw lengths were measured on the CAD bodies. Screws are DIN 912 socket head cap screws, A2 stainless, unless noted. The visible top-cover, boot-cover and dummy-plate screws are black steel (12.9) in the original build. Fasteners are cheap and usually sold in packs of 50–200, so buy a few spares.

|   | Item | Qty | Buy / files |
|:-:|---|---|---|
| <img src="images/bom/base_plates.png" width="64" alt="" /> | Base plates: side plates ×2, cam plates ×2,<br/>large, small, top, bottom and dummy plates<br/>*laser cutting, 5 mm stainless steel* | 9 | [DXF](../hardware/DXF/Base%20plates/LASER%20-%20Export%20INOX%205mm.dxf) |
| <img src="images/bom/main_shaft.png" width="64" alt="" /> | Main shaft (grip mount)<br/>*MJF / SLS, PA12* | 1 | [STL](../hardware/STL/SLS%20printing%20for%20extra%20strength/SLS_3DPrint%20-%20main%20axis%20%20-0.2mm%20%2B%200.1mm%20mjf.stl)<br/>[Sculpteo](https://www.sculpteo.com/fr/) |
| <img src="images/bom/jack_mount.png" width="64" alt="" /> | Support (PDF step 0)<br/>*SLS / MJF* | 1 | [STL](../hardware/STL/Base/Others/SLS/fixation_pics.stl)<br/>[Sculpteo](https://www.sculpteo.com/fr/) |
| <img src="images/bom/base_prints.png" width="64" alt="" /> | Printed parts: housing, supports, brakes,<br/>spacers, covers… *FDM* | [§4.1](MANUAL.md#41-fdm-printed-parts) | [STL/Base](../hardware/STL/Base)<br/>STEP_1 … STEP_9 |
| <img src="images/bom/silicone_boot.png" width="64" alt="" /> | Silicone boot<br/>*cast silicone (≈ 30 g), printed mould* | 1 | Mould: [STEP](../hardware/STEP/Solicon_mold.step)<br/>Shape: [STL](../hardware/STL/Base/Others/Silicon/rubber.stl)<br/>[silicone](https://www.amazon.fr/dp/B0C2ZLPJ27) |
| <img src="images/bom/tube_rod.png" width="64" alt="" /> | Steel tube Ø10 mm and steel rod Ø8 mm<br/>*cut to length (lengths in `Base.step`)* | 2 + 2 | [tube](https://www.leroymerlin.fr/produits/quincaillerie/corniere-tube-tole-et-profile/corniere-et-profile/profile-fer-brut/tube-rond-acier-brut-noir-lisse-l-1000-mm-x-diam-10-mm-80112305.html) · [rod](https://www.leroymerlin.fr/produits/quincaillerie/corniere-tube-tole-et-profile/corniere-et-profile/profile-acier/tube-rond-plein-acier-lamine-a-chaud-standers-8-mm-l-1-m-87825735.html)<br/>(Leroy Merlin) |
| <img src="images/bom/boards_base.png" width="64" alt="" /> | Electronic boards: base controller,<br/>encoder X and encoder Y<br/>*PCB with SMT assembly* | 3 | [JLCPCB](https://jlcpcb.com/)<br/>parts: [LCSC](https://www.lcsc.com/)<br/>([manual §5](MANUAL.md#5-electronics)) |
| <img src="images/bom/screw_3_4.png" width="64" alt="" /> | M3×4 | 2 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_3_8.png" width="64" alt="" /> | M3×8 | 11 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_3_10.png" width="64" alt="" /> | M3×10 | 1 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_3_14.png" width="64" alt="" /> | M3×14 | 8 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_4_8_black.png" width="64" alt="" /> | M4×8, black (boot cover plate) | 5 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-acier-12-9-noir-filetage-total-din-912-tchca12noef/) |
| <img src="images/bom/screw_4_10.png" width="64" alt="" /> | M4×10 | 3 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_4_12.png" width="64" alt="" /> | M4×12 | 1 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_4_18.png" width="64" alt="" /> | M4×18 | 1 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_4_20_black.png" width="64" alt="" /> | M4×20, black (top plate) | 2 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-acier-12-9-noir-filetage-total-din-912-tchca12noef/) |
| <img src="images/bom/screw_4_25.png" width="64" alt="" /> | M4×25 | 5 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_4_25_black.png" width="64" alt="" /> | M4×25, black (dummy plate) | 4 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-acier-12-9-noir-filetage-total-din-912-tchca12noef/) |
| <img src="images/bom/screw_4_30.png" width="64" alt="" /> | M4×30 | 10 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_4_30_black.png" width="64" alt="" /> | M4×30, black (top plate) | 2 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-acier-12-9-noir-filetage-total-din-912-tchca12noef/) |
| <img src="images/bom/screw_4_60.png" width="64" alt="" /> | M4×60 | 2 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-partiel-din-912-tchca2pf/)<br/>(partial thread) |
| <img src="images/bom/button_8_90.png" width="64" alt="" /> | M8×90 button head screw<br/>(ISO 7380, class 10.9) | 4 | [Vis-express](https://www.vis-express.fr/vis-metaux-bhc-tete-bombee-hexagonal-creux-filetage-total-classe-109-hexagonal-creux-iso-7380-filetage-total/12952-vis-metaux-bhc-tete-bombee-hexagonal-creux-m8x90-filetage-total-classe-109-cle-de-5-hc5-acier-brut.html) |
| <img src="images/bom/insert_3.png" width="64" alt="" /> | Heat-set insert M3<br/>(Ruthex M3 "short", 4 mm) | 13 | [Ruthex](https://www.ruthex.de/en/collections/gewindeeinsatze/products/ruthex-gewindeeinsatz-m3s-100stuck-rx-m3x4-0-short-messing-gewindebuchsen-fur-3d-druck) |
| <img src="images/bom/insert_4.png" width="64" alt="" /> | Heat-set insert M4<br/>(Ruthex M4 "short", 4 mm) | 4 | [Ruthex](https://www.ruthex.de/en/collections/gewindeeinsatze/products/ruthex-gewindeeinsatz-m4s-50-stuck-rx-m4x4-0-short-messing-gewindebuchsen-fur-3d-druck) |
| <img src="images/bom/sqnut_3.png" width="64" alt="" /> | Square nut M3 | 1 | [Vis-express](https://www.vis-express.fr/ecrou-carres/56453-ecrou-carres-m3-8x8x16-acier-zingue-blanc.html) |
| <img src="images/bom/sqnut_4.png" width="64" alt="" /> | Square nut M4 (7×7×2.2 mm) | 6 | [Vis-express](https://www.vis-express.fr/ecrou-carres/31209-ecrou-carres-m4-7x7x22-acier-zingue-blanc.html) |
| <img src="images/bom/barrel.png" width="64" alt="" /> | Barrel nut M4 | 2 |  |
| <img src="images/bom/washer_3.png" width="64" alt="" /> | Nylon washer M3 | 11 | [Vis-express](https://www.vis-express.fr/rondelle-plate-nylon-m/34545-rondelle-plate-nylon-m3x8x08-m.html) |
| <img src="images/bom/washer_4.png" width="64" alt="" /> | Nylon washer M4 | 4 | [Bricovis](https://www.bricovis.fr/produit-rondelle-nylon-din-125-rondin125nyl/) |
| <img src="images/bom/washer_4_9.png" width="64" alt="" /> | Washer M4, steel (DIN 125, Ø9 mm)<br/>one on each centring spring | 2 | [Bricovis](https://www.bricovis.fr/produit-rondelle-inox-a2-din-125a-ron125aa2/) |
| <img src="images/bom/ring.png" width="64" alt="" /> | Shaft retaining ring Ø8 mm<br/>(circlips of the cam barrel nuts, step 1) | 2 | [Vis-express](https://www.vis-express.fr/bague-de-butee-pour-arbre-inox-a1-din9925/389971-bague-de-butee-pour-arbre-de-diametre-8-inox-a1.html) |
| <img src="images/bom/brakering.png" width="64" alt="" /> | Brake ring: steel tube 17 × 19.3 × 10 mm<br/>with an M3 hole, around each bearing lock<br/>(steps 4 and 6) | 2 |  |
| <img src="images/bom/bearing_604.png" width="64" alt="" /> | Ball bearing 604ZZ (4×12×4 mm) | 6 | [123roulement](https://www.123roulement.com/roulement-palier/roulement-bille/simple-rangee/604-zz) |
| <img src="images/bom/bearing_685.png" width="64" alt="" /> | Ball bearing 685-2RS (5×11×5 mm) | 2 | [123roulement](https://www.123roulement.com/roulement-palier/roulement-bille/simple-rangee/685-2rs) |
| <img src="images/bom/bearing_688.png" width="64" alt="" /> | Ball bearing 688ZZ, thin (8×16×4 mm) | 4 | [123roulement](https://www.123roulement.com/roulement-palier/roulement-bille/simple-rangee/688-zz-w4) |
| <img src="images/bom/bearing_61803.png" width="64" alt="" /> | Ball bearing 61803-2RS (17×26×5 mm)<br/>3 pressed into the side plates<br/>and the large plate, 1 loose | 4 | [123roulement](https://www.123roulement.com/roulement-palier/roulement-bille/simple-rangee/61803-2rs) |
| <img src="images/bom/spring.png" width="64" alt="" /> | Compression spring, Ø12 mm outer<br/>diameter (yellow die-spring type) | 2 | [Amazon](https://www.amazon.fr/dp/B0B5HW74ZP) |
| <img src="images/bom/feltstrip.png" width="64" alt="" /> | Felt strip, self-adhesive (brakes) | 2 | [Amazon](https://www.amazon.fr/dp/B08BKTY2MK) |
| <img src="images/bom/magnet.png" width="64" alt="" /> | Neodymium disc magnet<br/>**5×2 mm, diametrically magnetised** | 2 | [TinyTronics](https://www.tinytronics.nl/en/mechanics-and-actuators/parts/magnets/neodymium-magnet-5x2mm-diametrically-magnetized) |
| <img src="images/bom/jack_socket.png" width="64" alt="" /> | 4-pole jack socket, female<br/>(grip connector) | 1 | [Amazon](https://www.amazon.fr/dp/B0BZWDHQZ6) |
| <img src="images/bom/jst_cable.png" width="64" alt="" /> | Encoder cables, crimped: JST PH 4-pin<br/>housings ×6, crimp contacts ×24,<br/>4-wire flat cable, 28 AWG | 3 | [housings](https://www.lcsc.com/product-detail/C7437203.html)<br/>[contacts](https://www.lcsc.com/product-detail/C18077991.html)<br/>[cable](https://www.amazon.fr/dp/B0CDPLTQZ3) |
| <img src="images/bom/usb_cable.png" width="64" alt="" /> | USB-C to USB-A data cable, 2 m | 1 | [Amazon](https://www.amazon.fr/dp/B071LPWFJ2) |

> In the CAD, the names of a few cover screws do not match their length: the bodies named `M4x25` are M4×20 and those named `M4x20` are M4×30. The lengths above are the measured ones. If a count looks wrong during assembly, check `Base.step`.

## 2. Grip (per grip)

|   | Item | Qty | Buy / files |
|:-:|---|---|---|
| <img src="images/bom/grip_top_plate.png" width="64" alt="" /> | Grip top plate<br/>*SLS / MJF (best) or FDM* | 1 | [STL](../hardware/STL/SLS%20printing%20for%20extra%20strength/plate%20grip.stl)<br/>FDM: [plate.stl](../hardware/STL/Grip%20G1/plate.stl)<br/>[Sculpteo](https://www.sculpteo.com/fr/) |
| <img src="images/bom/grip_prints.png" width="64" alt="" /> | Printed parts: body, linker, junction,<br/>PCB spacer *FDM* | [§4.1](MANUAL.md#41-fdm-printed-parts) | [Grip G1](../hardware/STL/Grip%20G1)<br/>or [Grip G2](../hardware/STL/Grip%20G2) |
| <img src="images/bom/screw_1_6_4.png" width="64" alt="" /> | M1.6×4 | 2 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_3_6.png" width="64" alt="" /> | M3×6 | 4 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_3_8.png" width="64" alt="" /> | M3×8 | 2 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_3_10.png" width="64" alt="" /> | M3×10 (PCB mounting) | 2 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/screw_3_20.png" width="64" alt="" /> | M3×20 | 4 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-inox-a2-filetage-total-din-912-tchca2ef/) |
| <img src="images/bom/insert_3.png" width="64" alt="" /> | Heat-set insert M3 (short) | 12 | [Ruthex](https://www.ruthex.de/en/collections/gewindeeinsatze/products/ruthex-gewindeeinsatz-m3s-100stuck-rx-m3x4-0-short-messing-gewindebuchsen-fur-3d-druck) |
| <img src="images/bom/washer_3.png" width="64" alt="" /> | Nylon washer M3 | 2 | [Vis-express](https://www.vis-express.fr/rondelle-plate-nylon-m/34545-rondelle-plate-nylon-m3x8x08-m.html) |
| <img src="images/bom/push_button.png" width="64" alt="" /> | 16 mm round momentary push<br/>button with LED (NO/NC contacts) | 1 | [Heschen](https://heschen.com/products/heschen-16mm-round-push-button-switch-hs-16-2no-2nc-momentary-type-12v-24v-110v-220v-white-led-lamp-8-pin-5-pack?variant=43246829961369) |
| <img src="images/bom/mini_stick.png" width="64" alt="" /> | Analog mini-stick, console-controller<br/>type, 5-pin FPC (0.5 mm pitch) | 1 | [AliExpress](https://fr.aliexpress.com/item/1005006607441041.html) |
| <img src="images/bom/jack_plug.png" width="64" alt="" /> | 4-pole jack plug, male | 1 | [Amazon](https://www.amazon.fr/dp/B0BZWDKJ74) |
| <img src="images/bom/jst_cable.png" width="64" alt="" /> | Grip cable, crimped: JST PH 4-pin<br/>housings ×2, crimp contacts ×8,<br/>4-wire flat cable, 28 AWG | 1 | [housings](https://www.lcsc.com/product-detail/C7437203.html)<br/>[contacts](https://www.lcsc.com/product-detail/C18077991.html)<br/>[cable](https://www.amazon.fr/dp/B0CDPLTQZ3) |
| <img src="images/bom/pcb_grip.png" width="64" alt="" /> | Grip PCB<br/>*PCB with SMT assembly* | 1 | [JLCPCB](https://jlcpcb.com/) |

## 3. Bracket

|   | Item | Qty | Buy / files |
|:-:|---|---|---|
| <img src="images/bom/bracket_plates.png" width="64" alt="" /> | Bracket plates P1 and P2<br/>*plasma or laser cutting, 5 mm steel,<br/>then bending* | 2 | [P1](../hardware/DXF/Bracket/PLASMA%20Export%20dxf%20P1%205mm.dxf) · [P2](../hardware/DXF/Bracket/PLASMA%20Export%20dxf%20P2%205mm.dxf)<br/>(DXF) |
| <img src="images/bom/toggle_clamp.png" width="64" alt="" /> | Toggle clamp<br/>(Bessey STC-IHH25 or equivalent) | 1 | [GetGoods](https://www.getgoods.com/fr-fr/products/310054/Presse-genouillire-STC-IHH25-Bessey.html) |
| <img src="images/bom/screw_6_8_black.png" width="64" alt="" /> | M6×8, black | 4 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-acier-12-9-noir-filetage-total-din-912-tchca12noef/) |
| <img src="images/bom/screw_6_12_black.png" width="64" alt="" /> | M6×12, black (14 mm maximum) | 2 | [Bricovis](https://www.bricovis.fr/produit-vis-a-tete-cylindrique-hexagonale-creuse-acier-12-9-noir-filetage-total-din-912-tchca12noef/) |

## 4. Extra tools when sourcing yourself

- **Programming:** an ISP programmer (USBasp, or an Arduino Uno as *Arduino as ISP*) with a 6-pin cable, plus the Arduino IDE or PlatformIO. See [manual §6](MANUAL.md#6-programming-the-boards).
- **Encoder and grip cables:** crimping pliers for JST PH contacts (2.0 mm pitch, 24–30 AWG).
- **Silicone boot:** two-part casting silicone, mixing cups and the printed mould. See [manual §4.2](MANUAL.md#42-other-parts).

## 5. Indicative cost

At the author's 2024–2025 bulk purchase prices, the material cost was about **€111 for the base** (including the stainless plates, SLS shaft, bearings and electronic components), **€16 for a grip** (excluding filament) and **€27 for the bracket** (mostly the toggle clamp, excluding the steel plates). A one-off build costs more because of minimum order quantities, shipping and PCB assembly fees.
