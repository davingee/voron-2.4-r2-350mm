# Parts Order

Prices come from web search snippets on 2026-11-21 and are not confirmed on the vendor pages. Check each listing for current price, stock and shipping before ordering.

## 1. Tap rail and carriage (replaces the carriage that lost its bearings)

**Decision: buying the BIQU CNC Voron Tap V2.0 instead** ($47.99 on Amazon). It replaces the whole Tap, has its own HIWIN MGN7H rail built in, and needs no printed parts. BIQU is BigTreeTech's brand, the same maker as the EBB SB2209. The options below are kept for reference.

The Tap manual (`docs/Assembly_Manual_Tap.pdf`) specifies:
- 1 × **50 mm MGN9 rail**
- 1 × **MGN9H carriage**, medium preload (**Z1**) preferred; light preload also works. The carriage must be removable from the rail.

Buy the rail and carriage together. A carriage from a different brand may not fit the old rail properly.

| Option | Price (USD) | Notes |
|---|---|---|
| [West3D: 50 mm MGN9H 440C stainless rail for Voron Tap](https://west3d.com/products/50mm-mgn9h-stainless-steel-440c-linear-rail-for-voron-tap) | $9.99 | Includes Z1 carriage, pre-lubed, cut to 50 mm. US shipping. Listing may be old; check price. |
| [Same rail on eBay](https://www.ebay.com/itm/115885004542) | $9.99 | Same CNA/West3D part |
| [KB3D: MGN9H rail with carriage, 50 mm](https://kb-3d.com/store/voron/714-kb3d-voron-tap-upgrade-kit-configurable-1669607433315.html) | $16.29 | Check the preload option |
| [DigMach: Voron Tap kit](https://www.digmach.com/products/voron-tap-kit) | $14.94 | Rail + carriage + magnets + inserts + screws + Opto Tap PCB. Useful if anything else on the Tap is worn. |

**Pick:** West3D, quantity 2 (one spare). Carriage balls get lost easily.

## 2. Galileo 2 extruder

For a Stealthburner, use the **G2E** printed parts, which drop in where the Clockwork 2 was. G2SA is the standalone version for other toolheads. Both use the same hardware kit. The G2E keeps the CW2-style front mounting that Tap needs.

| Option | Price (USD) | Notes |
|---|---|---|
| [LDO store: Galileo 2 Extruder Kit](https://store.ldomotion.com/products/ldo-galileo-2-extruder-kit-9-1-planetary-gearbox-voron-stealthburner-cw2-drop-in-replacement) | $48.99 | Official LDO kit |
| [Trianglelab: Galileo 2 Extruder Kit](https://trianglelab.net/products/galileo-2-extruder-kit-z-drive-kit) | $42.05 (sale, normally $53.90) | Ships from China |
| [Filastruder: LDO Galileo v2 G2E/G2SA kit](https://www.filastruder.com/products/ldo-galileo-v2-kit) | $49.99 | US seller; was sold out |

**Pick:** LDO, Filastruder and Trianglelab direct were all sold out on 2026-11-27. Buying the Trianglelab kit from [p3d.mx](https://p3d.mx/products/galileo-2-extruder) for $59.00 (in stock). Includes motor, gears, bearings, screws and heat-set inserts.

## 3. Galileo 2 printed parts

| Option | Price (USD) | Notes |
|---|---|---|
| Print them yourself | filament only | STLs: [JaredC01/Galileo2](https://github.com/JaredC01/Galileo2) (G2E folder). ABS/ASA, 0.2 mm layers, 4 walls, 40% infill. Print **before** taking the old extruder off. |
| [Etsy: G2SA printed parts](https://www.etsy.com/listing/1576835363/galileo-2-standalone-extruder-g2sa-beta) | $10.99+ | Standalone (G2SA) version, **not** the G2E parts a Stealthburner needs |

**Pick:** print them yourself.

## 4. Phaetus Rapido 2 HF hotend (replaces the Dragon High Flow)

**Buy the PT1000 version.** `printer.cfg` reads the hotend sensor through the EBB's MAX31865 (`sensor_type: MAX31865`), which is set up for a PT1000. The 104NT version would need different wiring and config.

HF is rated up to 45 mm³/s. UHF (up to 75 mm³/s) is longer and only worth it if you print very fast.

| Option | Price (USD) | Notes |
|---|---|---|
| [West3D: Rapido 2 HF/UHF, 104NT and PT1000](https://west3d.com/products/rapido-hot-end-high-flow-tl-phaetus) | from $84.99 (sale, normally $99.99) | US seller. Select HF + PT1000. |
| [MatterHackers: Rapido 2 High Flow, 24 V](https://www.matterhackers.com/store/l/phaetus-rapido-2-hotend/sk/MHLRSM03) | $89.00 | Check which sensor it ships with |
| [Phaetus official store](https://www.phaetus.com/en-us/products/rapido2) | $89.00 (normally $99.00) | Was listed as pre-order |
| [Formbot: Rapido 2.0 (genuine Phaetus)](https://www.formbot3d.com/products/rapido-20-hotend-genuine-phaetus) | $85.00 (checked on the page 2026-11-27) | Your kit vendor. PT1000 option is rated to 350°C. |

**Pick:** Formbot, **PT1000 (350°C) + HF**, $85.00.

**Fit:** Stealthburner uses different printhead parts for each hotend. Before the swap, print the Rapido-specific Stealthburner printhead parts from [VoronDesign/Voron-Stealthburner](https://github.com/VoronDesign/Voron-Stealthburner) (STLs > Stealthburner > Printheads). Check that the Rapido 2 HF length matches the Rapido HF parts there.

## 5. Getting the printed parts while the printer is down

**Plan:** the CNC Tap V2 needs no printed parts. The Stealthburner printhead comes from West3D and the G2E parts from Etsy, so nothing needs printing at home.

**Stealthburner printhead: buying from West3D.** Voron Stealthburner (SB) High Temp Carbon HTN Nylon, hot end option **Rapido 2 HF**, $24.00 (Black Friday 2026, normally $31.99), SKU WES0830. Heat deflection temperature 220°C. Check the description for whether it includes the CW2 extruder parts. Galileo 2 still needs its own G2E parts.

If you need someone else to print them:

| Source | Price (USD) | Notes |
|---|---|---|
| [Etsy: Galileo 2 (G2E) printed parts for Stealthburner](https://www.etsy.com/listing/1562647838/galileo-2-g2e-3d-printed-parts-for-voron) | ~$19–21 | ABS/ASA, Voron print settings. Correct G2E version. |
| [Etsy: Stealthburner + CW2/Galileo 2 set](https://www.etsy.com/listing/1479933580/voron-stealthburner-and-clockwork-2) | varies | Ask the seller for **Rapido** printhead parts |
| [Etsy: Stealthburner printed parts (search)](https://www.etsy.com/market/stealthburner_printed) | varies | Many sellers take custom STL requests |
| Voron PIF (Print It Forward) | varies | Community printers checked against Voron quality standards. Ask in the Voron Discord. |
| Local makerspace or library | low | Make sure they can print **ABS/ASA**. PLA softens near the hotend. |

Whoever prints them needs: G2E parts from [JaredC01/Galileo2](https://github.com/JaredC01/Galileo2), plus Stealthburner Rapido printhead parts from [VoronDesign/Voron-Stealthburner](https://github.com/VoronDesign/Voron-Stealthburner). Material: ABS or ASA.

## Order summary (final, 2026-11-27)

| Status | Item | Store | Price (USD) |
|---|---|---|---|
| ✅ Ordered 2026-11-27 (ref 8217218877955605), arrives Dec 7–14 | [Trianglelab/Phaetus Rapido 2.0 HF, PT1000, no plug](https://www.aliexpress.com/item/3256813250219684.html) | AliExpress (DFORCE Trianglelab Store) | $81.67 |
| ✅ Ordered 2026-11-27 (ref 8217218877935605), arrives Dec 7–14 | [Mellow/LDO Galileo 2 kit, variant "G2 Extruder"](https://www.aliexpress.us/item/3256806124081197.html) | AliExpress (Mellow 3D Official Store) | $44.00 |
| ⬜ To order | [BIQU CNC Voron Tap V2.0](https://www.amazon.com/dp/B0CNXLW8NF), Omron EE-SX4320, built-in HIWIN MGN7H rail | Amazon | $47.49 |
| ⬜ To order | [Voron Stealthburner HTN carbon nylon, **Rapido 2 HF**](https://west3d.com/products/voron-stealthburner-sb-high-temp-carbon-htn-nylon?variant=44390010749140) | West3D | $31.30 |
| ⬜ To order | [Galileo 2 (G2E) printed parts](https://www.etsy.com/listing/1562647838/galileo-2-g2e-3d-printed-parts-for-voron?variation0=5529837473&variation1=4633478789), ABS, ECAS coupler | Etsy (3DLabsPrinting) | $20.99 |
| ⬜ To order | M3×5×4 heat-set inserts, about 50 | any | ~$8 |
| | **Total (with inserts)** | | **~$233.45** |

Have on hand:
- [ ] M3×5×4 heat-set inserts, a pack of about 50 (the G2 kit has 16; the Stealthburner parts need more)
- [ ] The ECAS04 from the old CW2, to reuse on the G2E
- [ ] Spare connector crimps, in case the Rapido heater/PT1000 or G2 motor plugs don't match the EBB ports

The sections above are earlier research, kept for reference.

## After the parts arrive

- [ ] Install the CNC Tap V2. Plug its sensor into the same EBB port as the old Tap (`pin: ^EBBCan:gpio22`). `QUERY_PROBE` should say "open" at rest and "TRIGGERED" with the toolhead lifted. If it's backwards, use `^!EBBCan:gpio22`.
- [ ] `PROBE_ACCURACY` (range under about 0.005 mm).
- [ ] `SHAPER_CALIBRATE`, then `SAVE_CONFIG` (toolhead weight changes).
- [ ] Install Galileo 2. Update `[extruder]` in `printer.cfg`: `rotation_distance: 47.088` (Galileo 2 starting value), `gear_ratio: 9:1`, and `run_current` per the LDO motor spec.
- [ ] Calibrate extruder steps (extrude 100 mm, measure, adjust `rotation_distance`).
- [ ] Re-tune pressure advance.
- [ ] Install Rapido 2 HF. Keep `sensor_type: MAX31865` (PT1000). Run `PID_CALIBRATE HEATER=extruder TARGET=250` and `SAVE_CONFIG`. `max_temp: 280` can stay.
- [ ] Re-check `z_offset` (`PROBE_CALIBRATE`). A different carriage or toolhead weight can shift it.
