# Dual-Path PCB Manufacturing & Assembly Specification — 12V/24V Solar Battery LVD & Thermal Protection PCB

## 1. Factory 2-Layer FR4 Production (`manufacturing/*_gerbers.zip`)

- **Dimensions:** `82.0 mm × 62.0 mm` (`±0.2 mm` CNC routed outline + internal `Edge.Cuts` isolation slots where applicable).
- **Stackup:** 2-Layer `FR-4 TG135–150`, `1.6 mm` thickness, `1 oz (35 µm)` outer copper, green/blue LPI solder mask, white top silkscreen, `HASL (Lead-Free)` surface finish.
- **IPC-2221 Trace & Clearance Rules:**
  - Logic / analog signal tracks: `0.40 mm – 0.80 mm` (`>= 0.30 mm` clearance).
  - Power & high-current load tracks: `1.80 mm – 2.80 mm` with `F.Mask` / `B.Mask` solder-tinning windows on `>5A` paths.
  - Continuous `B.Cu` ground pour with `0.45 mm` clearance and thermal relief spokes for clean hand/wave soldering.

## 2. Local Single/Double-Sided Workshop Prototyping (`FeCl3` / UV / Toner Transfer)

Designed so the board can also be fabricated locally using standard copper-clad laminate without plated through-holes:
1. **Copper-Clad Prep:** Scour `1.6 mm` `1 oz` single- or double-sided FR-4 with 1000-grit wet sandpaper + isopropyl/acetone degrease.
2. **Artwork Transfer:** Print `B.Cu` (mirrored for top transfer) at exact `1:1 (100%)` scale on glossy transfer paper (`170–200 °C` laminator/iron) or dry-film UV negative photoresist.
3. **Etching:** Agitated warm (`40–45 °C`) **Ferric Chloride (`FeCl3`)** or **Sodium Persulfate** bath (`8–14 minutes`); minimum local signal width `>= 0.8 mm`, power buses `>= 2.0 mm`, pad outer diameter `>= 2.0 mm` to prevent annular ring lifting during drilling.
4. **Drilling & Tinning:** Carbide bits `0.8 mm` (ICs/resistors), `1.0 mm` (`TO-220`/diodes), `1.2–1.5 mm` (Phoenix terminal blocks & relays); coat exposed high-current copper buses with `63/37` or `Sn99.3Cu0.7` solder braid/layer.

## 3. Board-Specific Safety & Testing Notes
- **High-Current Parallel MOSFETs (`Q1/Q2`):** Combined `Rds(on) < 9 mΩ` eliminates heatsink requirement up to `15A` continuous load.
- **Calibration:** Set bench PSU to `11.40 V` and adjust `RV1` until `GATE_CMD` transitions LOW; sweep up to verify clean snap-ON around `12.6 V`.
