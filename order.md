# Parts Order

Prices come from web search snippets on 2026-11-21 and are not confirmed on the vendor pages. Check each listing for current price, stock and shipping before ordering.

## 1. Tap rail and carriage (replaces the carriage that lost its bearings)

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

**Pick:** LDO store or Filastruder (if in stock), so you get the genuine LDO kit.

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
| [Formbot: Rapido 2.0 (genuine Phaetus)](https://www.formbot3d.com/products/rapido-20-hotend-genuine-phaetus) | not shown in search | Your kit vendor |

**Pick:** West3D, HF + PT1000. Can ship in the same order as the Tap rail.

**Fit:** Stealthburner uses different printhead parts for each hotend. Before the swap, print the Rapido-specific Stealthburner printhead parts from [VoronDesign/Voron-Stealthburner](https://github.com/VoronDesign/Voron-Stealthburner) (STLs > Stealthburner > Printheads). Check that the Rapido 2 HF length matches the Rapido HF parts there.

## 5. Getting the printed parts while the printer is down

**Simplest path:** order the Tap rail first (about $10, US shipping). Once Tap works, the printer can print the G2E and Rapido printhead parts itself. The other sources below cost more and take as long or longer.

If you need someone else to print them:

| Source | Price (USD) | Notes |
|---|---|---|
| [Etsy: Galileo 2 (G2E) printed parts for Stealthburner](https://www.etsy.com/listing/1562647838/galileo-2-g2e-3d-printed-parts-for-voron) | ~$19–21 | ABS/ASA, Voron print settings. Correct G2E version. |
| [Etsy: Stealthburner + CW2/Galileo 2 set](https://www.etsy.com/listing/1479933580/voron-stealthburner-and-clockwork-2) | varies | Ask the seller for **Rapido** printhead parts |
| [Etsy: Stealthburner printed parts (search)](https://www.etsy.com/market/stealthburner_printed) | varies | Many sellers take custom STL requests |
| Voron PIF (Print It Forward) | varies | Community printers checked against Voron quality standards. Ask in the Voron Discord. |
| Local makerspace or library | low | Make sure they can print **ABS/ASA**. PLA softens near the hotend. |

Whoever prints them needs: G2E parts from [JaredC01/Galileo2](https://github.com/JaredC01/Galileo2), plus Stealthburner Rapido printhead parts from [VoronDesign/Voron-Stealthburner](https://github.com/VoronDesign/Voron-Stealthburner). Material: ABS or ASA.

## Order summary

| Item | Qty | Est. (USD) |
|---|---|---|
| West3D 50 mm MGN9H rail + Z1 carriage | 2 | $19.98 |
| LDO Galileo 2 kit | 1 | $48.99 |
| G2E printed parts | 1 set | self-printed |
| Phaetus Rapido 2 HF, PT1000 (West3D) | 1 | $84.99 |
| Stealthburner Rapido printhead parts | 1 set | self-printed |
| **Total before shipping and tax** | | **~$154** |

## After the parts arrive

- [ ] Swap the Tap rail/carriage. Grease lightly. Check the toolhead moves freely up and down and drops back onto the magnets.
- [ ] Install Galileo 2. Update `[extruder]` in `printer.cfg`: `rotation_distance`, `gear_ratio: 9:1`, `run_current` (values from the LDO/Galileo 2 docs).
- [ ] Calibrate extruder steps (extrude 100 mm, measure, adjust `rotation_distance`).
- [ ] Re-tune pressure advance.
- [ ] Install Rapido 2 HF. Keep `sensor_type: MAX31865` (PT1000). Run `PID_CALIBRATE HEATER=extruder TARGET=250` and `SAVE_CONFIG`. `max_temp: 280` can stay.
- [ ] Re-check `z_offset` (`PROBE_CALIBRATE`). A different carriage or toolhead weight can shift it.
