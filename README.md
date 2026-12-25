# AEG / Electrolux condenser dryer (MACS bus) → Home Assistant (ESPHome, read-only)

Reads the internal **MACS** bus between the control panel and the main board of an **AEG T6DBG28SC** condenser dryer
(heating element, **not** a heat pump) with a NodeMCU – no Wi-Fi module, no cloud, nothing is sent to the dryer.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

**Tested on:** AEG T6DBG28SC, PNC 916 097 883 00, type TC16H67HW, main board **EDR16H30HA** (2016).
Other Electrolux/AEG dryers with an EDR16 board and the same MACS connector will very likely work too.

## Entities
* **State** – program selection / drying / finished / paused / interrupted / delayed start / off
* **Phase** – drying, cooling, anti-crease · **program** · selected **dryness level** · **achieved dryness**
* **Remaining time** (e.g. "1:27 h" / "45 min"), **finish time**, **progress %**, delayed-start countdown
* Options (delicate, extra-sensitive, anti-crease extension), **max. load** of the program
* **Door open** (verified), **water container full – dryer stopped**, **clean filter / condenser** reminders, error/warning
* Bus OK, bytes/frames per minute (diagnostics)


![wiring](docs/wiring.png)

## Where are the connectors
Remove the top cover; both connectors are on the back of the **control panel** module:

![MACS connector and Wi-Fi port](docs/macs-connector.jpg)

### 1) MACS bus connector (data)
The cable between the panel and the main board (6-position connector, 5 wires, position 5 empty as a key).
Positions counted **from the left**, measured with the dryer ON against position 4:

| Pos. | Voltage | Use |
|---|---|---|
| 1 | 14.6 V | **never connect** |
| 2 | 5 V | do not connect |
| **3** | 0 V idle (inverted bus) | **DATA** → divider → D7 |
| **4** | GND | GND |
| 5 | – | empty (key) |
| 6 | 9 V | **never connect** |

Tap position 3 **without cutting** the wire (back-probe the connector). The bus is 5 V, the ESP8266 tolerates 3.3 V,
hence the divider: **DATA → 10k → D7, D7 → 10k + 10k → GND** (≈ 3.3 V on D7).

### 2) Wi-Fi (NIU) module port (power for the ESP) – recommended
Dryers sold without Wi-Fi have an **empty 4-pin socket** on the panel board (next to the S141 / S90 marks) meant for
the Electrolux NIU Wi-Fi module. Pinout (from the left), according to the module's public FCC documentation
([fccid.io/2AIBX-NIUXL](https://fccid.io/2AIBX-NIUXL)) and verified by measuring:

| Pin | Signal | Use |
|---|---|---|
| 1 | GND | → NodeMCU **G** |
| 2 | +5 V (the module draws up to ~400 mA) | → NodeMCU **VIN** |
| 3 | module RX | not used |
| 4 | module TX (open collector) | not used |

![Empty Wi-Fi (NIU) port](docs/wifi-port.jpg)

Why power the ESP from the dryer:
* the ESP stays **completely inside** the dryer – no cable to the outside (important, see safety below)
* no extra charger; the ESP switches off together with the dryer – Home Assistant then shows "off" (handled by the firmware)
* **never connect USB at the same time** – flash the first firmware on the bench, then update **OTA**
  (OTA works only while the dryer is switched on)

No Wi-Fi port on your dryer? Use a USB charger – but remember the whole ESP is at the dryer's GND potential:
put it in an insulated box and never connect that USB cable to a PC.

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities and values from my installation.*

## Protocol
* 9600 **8E1, inverted**, frame `C9 <dest> <src> <len> <data…> <XOR of all bytes>`, ACK `98 xx xx`, heartbeat `5F 03` every 3 s
* addresses: 0x22 main board, 0x2A panel, 0x30 motor module
* `52 03 [state] [phase] 00 [dryness] … [cleaning bits] [flags] 40 00` – flags bit 0x02 = **door open** (verified),
  cleaning bits 01 filter / 02 condenser / 04 container
* `56 03 00 HH LL` remaining minutes · `56 03 01 HH LL` delayed start ×10 s · `56 03 04 00 00 [kg×10]` max. load
* `50 03 …` program settings from the panel
* **Not verified yet:** error codes (message 0x57 was never captured on this dryer – the meaning comes from Electrolux
  washer notes), program 0A "Sportswear" and option bits 08 / 80. Everything else was verified on the real dryer.
* Full protocol notes: [docs/PROTOCOL.md](docs/PROTOCOL.md). Credits/inspiration: agocsdaniel/esphome_electrolux_macs.

## Code
The complete ESPHome firmware is in **[`aeg-dryer-macs.yaml`](aeg-dryer-macs.yaml)**.

1. In the ESPHome Device Builder (Home Assistant add-on) create a new device and replace its YAML with the content of `aeg-dryer-macs.yaml`
   (or copy the file into your `esphome/` folder).
2. Add these keys to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`
   (only the ones the YAML uses – look for `!secret`).
3. Adjust the pins / sensor addresses marked in the comments, then **Install** (first time over USB, later over Wi-Fi).
4. Home Assistant discovers the device automatically (ESPHome integration).

## Home Assistant examples
Notify when drying is finished and when the water container is full:
```yaml
automation:
  - alias: "Dryer finished"
    triggers:
      - trigger: state
        entity_id: sensor.aeg_dryer_state
        to: "Finished"
    actions:
      - action: notify.mobile_app_your_phone
        data:
          title: "Dryer"
          message: "Drying is finished"
  - alias: "Dryer – empty the water container"
    triggers:
      - trigger: state
        entity_id: binary_sensor.aeg_dryer_empty_water_container
        to: "on"
    actions:
      - action: notify.mobile_app_your_phone
        data:
          title: "Dryer"
          message: "Empty the water container"
```
Dashboard card:
```yaml
type: entities
title: Dryer
entities:
  - sensor.aeg_dryer_state
  - sensor.aeg_dryer_phase
  - sensor.aeg_dryer_program
  - sensor.aeg_dryer_remaining_time
  - sensor.aeg_dryer_ends_at
  - sensor.aeg_dryer_progress
  - binary_sensor.aeg_dryer_door_open
  - binary_sensor.aeg_dryer_empty_water_container
  - sensor.aeg_dryer_warning
```

## Troubleshooting
* **"MACS bus OK" off** – check the DATA wire (position 3) and the divider; with the dryer on you should see > 1000 bytes/min.
* **State stays "Off"** – the ESP sees no heartbeat; the dryer may be in standby or the data wire is on the wrong position.
* **ESP reboots when the dryer starts** – power it from the Wi-Fi module port (5 V), not from a weak USB charger next to the motor.

## ⚠️ Safety & disclaimer

* **The dryer's low-voltage GND is tied to mains NEUTRAL – the electronics are NOT isolated.** On my unit an RCD tripped
  while soldering with the dryer "off" via a smart plug (it switched only the phase). **Always pull the plug out of the socket.**
* Never connect the ESP to a PC (USB) while it is wired to the dryer.
* The ESP only **listens** (RX); nothing is sent to the appliance.
* Opening the appliance voids the warranty. **You do this at your own risk.**
* Not affiliated with the manufacturer; brand names are used only to describe compatibility.

## More projects by OLAF

* [bosch-oven-dbus-esphome](https://github.com/Olaf-laboratory/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [samsung-washer-ww90ta-esphome](https://github.com/Olaf-laboratory/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [acer-projector-rs232-esphome](https://github.com/Olaf-laboratory/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [viessmann-vitodens-opentherm-esphome](https://github.com/Olaf-laboratory/viessmann-vitodens-opentherm-esphome) – Viessmann Vitodens 111-W boiler – OpenTherm control (DIYLESS shield)
* [gas-meter-pulse-counter-esphome](https://github.com/Olaf-laboratory/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/Olaf-laboratory/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/Olaf-laboratory/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [wattrouter-eco-usb-reader](https://github.com/Olaf-laboratory/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/Olaf-laboratory/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)
* [tapo-c200-unbrick-uart-recovery](https://github.com/Olaf-laboratory/tapo-c200-unbrick-uart-recovery) – Tapo C200 v1 unbrick – UART console + hidden Ethernet recovery
* [solax-ev-charger-solar-home-assistant](https://github.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant) – SolaX X3-HAC EV charger – smart solar & off-peak charging (blueprints)
* [home-assistant-voice-pe-custom-wake-word](https://github.com/Olaf-laboratory/home-assistant-voice-pe-custom-wake-word) – Voice PE – train your own wake word (Home Assistant add-on)

## Author

**OLAF** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).
