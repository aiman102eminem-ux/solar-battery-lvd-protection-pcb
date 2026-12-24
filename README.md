# 12V/24V Solar Battery Low-Voltage Disconnect (LVD) & Thermal Protection PCB

![PCB Layout Render](docs/pcb_layout_render.png)

Hardware battery-bank protection PCB (`82 mm × 62 mm`, **KiCad 8**) engineered to prevent deep-discharge damage on `12V / 24V` solar storage systems using precision `LM393` positive-feedback hysteresis, `SMBJ30A` surge clamping, NTC over-temperature trip, and parallel `IRFZ44N` power MOSFETs.

![Schematic Diagram](docs/schematic_diagram.svg)

## NGSPICE Hysteresis Verification (`11.4 V` Trip / `12.6 V` Reconnect)

![NGSPICE Waveform](docs/spice_waveform.png)

---

## ملخص التصميم والتصنيع (Arabic Summary)

لوحة إلكترونية لحماية بطاريات منظومات الطاقة الشمسية (`12V/24V`) من التفريغ العميق والحرارة الزائدة باستخدام مقارن نافذة بتباطؤ موجب (`LM393 Hysteresis`) لمنع تذبذب الفصل عند ارتداد جهد البطارية، وترانزستورات `IRFZ44N` على التوازي لتمرير تيارات عالية بضياعات حرارية شبه معدومة، مع ملفات `Gerber` ومحاكاة `NGSPICE`.
