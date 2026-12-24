# AEG / Electrolux dryer (MACS bus) → Home Assistant (ESPHome, read-only)

Reads the internal **MACS** bus of an **AEG T6DBG28SC** heat-pump dryer (board EDR16) with a NodeMCU.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Entities
State (program selection / drying / finished / paused / interrupted / delayed start), phase (drying, cooling,
anti-crease), program, dryness level, remaining time, finish time, progress %, options, **door open**,
**water container full / clean filter** warnings, max. load, bus OK. _Entity names are in Czech in the YAML._

## Wiring
Connector at the panel (6 positions, from the left): 1 = 14.6 V · 2 = 5 V · **3 = DATA** · **4 = GND** · 5 = empty · 6 = 9 V
* pos. 3 DATA → 10k → node; node → **D7 (GPIO13)**; node → 10k → 10k → GND
* pos. 4 GND → G. Power: Wi-Fi module port pin 1 GND → G, pin 2 +5 V → VIN
* **Never connect** positions 1, 2, 6.

## Protocol
* 9600 **8E1, inverted**, frame `C9 <dest> <src> <len> <data…> <XOR of all bytes>`, ACK `98 xx xx`
* addresses: 0x22 main board, 0x2A panel, 0x30 motor/compressor inverter
* `52 03 [state] [phase] 00 [dryness] … [flags] 40 00` – state, flags bit 0x02 = **door open** (verified)
* `56 03 00 HH LL` remaining minutes · `56 03 01 HH LL` delayed start ×10 s · `50 03 …` program settings from the panel
* Full notes (Czech): [docs/PROTOCOL_cs.md](docs/PROTOCOL_cs.md). Credits/inspiration: agocsdaniel/esphome_electrolux_macs.

## ⚠️ Safety & disclaimer

* Mains-powered appliance – **unplug it / switch off the breaker** before opening it. Boards may not be isolated from mains.
* The ESP only **listens** (RX); nothing is sent to the appliance.
* Opening the appliance voids the warranty. **You do this at your own risk.**
* Not affiliated with the manufacturer; brand names are used only to describe compatibility.

## More projects by ZetorX

* [bosch-oven-dbus-esphome](https://github.com/HonzaZerak/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [samsung-washer-ww90ta-esphome](https://github.com/HonzaZerak/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [acer-projector-rs232-esphome](https://github.com/HonzaZerak/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [opentherm-boiler-esphome](https://github.com/HonzaZerak/opentherm-boiler-esphome) – OpenTherm gas boiler control (DIYLESS shield)
* [gas-meter-pulse-counter-esphome](https://github.com/HonzaZerak/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/HonzaZerak/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/HonzaZerak/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [wattrouter-eco-usb-reader](https://github.com/HonzaZerak/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [well-level-modbus-esphome](https://github.com/HonzaZerak/well-level-modbus-esphome) – Well water level & volume (RS485 Modbus)
* [robot-vacuum-door-servo-esphome](https://github.com/HonzaZerak/robot-vacuum-door-servo-esphome) – Servo door for a robot vacuum house
* [electricity-water-meter-esphome](https://github.com/HonzaZerak/electricity-water-meter-esphome) – Smart electricity meter (DLMS RS485) + water meter

## Author

**ZetorX** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).

---
### 🇨🇿 Česky
Odposlech sběrnice MACS sušičky AEG T6DBG28SC (EDR16) – stav, fáze, program, zbývající čas, dvířka, plná nádobka.
