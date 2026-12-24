# AEG T6DBG28SC (EDR16) dryer – MACS protocol

Physical layer: 9600 Bd, 8E1, inverted logic, 5 V. Connector at the panel (6 positions from the left):
1 = 14.6 V | 2 = 5 V | 3 = DATA | 4 = GND | 5 = empty | 6 = 9 V.

Frame: `C9 <dst> <src> <len> <data…> <XOR of all bytes>`  (on EDR10 boards it starts with 9C)
ACK: `98 <xor> <xor>`.  Addresses: 22 = main board, 2A = panel, 30 = motor inverter ("M1IB1602"), 00 = broadcast.

## Panel → main board
| Message | Meaning |
|---|---|
| `50 03 [level] 00 [options] [anti-crease] 00 [delay] 80 [program] 00` | program settings |
| `51 00 60 00 00 1B 03` | Start |
| `51 00 61` | back to program selection (after the end) |
| `51 00 62` | Pause |
| `51 00 7D 0A 01` | door opened / power on (EDR10: 7D = on/off) |

- **level**: 03 Iron dry, 05 Cupboard dry, 06 Cupboard dry +, 07 Extra dry (00 = time drying)
- **options (bits)**: 01 Sensitive, 02 Extra delicate (default for Duvet), 08 ?, 80 eco?
- **anti-crease**: 00 not available (Duvet), 01 standard, 03 +60 min, 04 +90 min
- **delay**: × 30 min (01 = 30 min … 28 = 20 h)
- **program**: 01 Cottons Eco, 02 Cottons, 03 Synthetics, 04 Mixed, 05 Delicates, 06 Easy iron,
  07 Bed linen, 08 Duvet, 09 Jeans, 0A Sportswear

## Main board → panel
| Message | Meaning |
|---|---|
| `52 03 [state] [a] 00 [dryness] 00 00 [b] 40 00` | machine state |
| `56 03 00 HH LL` | remaining time in minutes (FFFF = display off) |
| `56 03 01 HH LL` | time to delayed start × 10 s (sent every minute) |
| `56 03 04 00 00 KG` | max. load × 0.1 kg |
| `56 03 0B 00 00` | ? |
| `55 03 …` | additional program info (eco data?) |
| `5F 03` | heartbeat (every 3 s, only while the dryer is on) |

- **state**: 01 program selection, 02 drying, 03 finished, 04 paused, 08 delayed start (countdown),
  09 delayed start paused, 0B interrupted (door opened during a program)
- **a = PHASE** (verified): 01 drying/heating, 02 cooling, 04 anti-crease
- **dryness reached** (5th byte): 00 wet → 01, 02, 03 Iron dry … 05 Cupboard dry (verified: end of Duvet = 05), 07 Extra dry
  (on EDR10 this position is the "reached dryness level" – likely the same meaning)
- **cleaning needed** (byte before "b", verified): 01 filter, 02 condenser, 04 water container – 05 at the end of a program (reminder)
- **b (bits)**: 01 always set, 02 = door open (verified).
- **WATER CONTAINER FULL** (verified): the board switches to state 04 by itself (no command from the panel), 7th byte
  (after phase, dryness, 00) = 01, last byte 40 → 00: `52 03 04 01 00 00 01 00 01 00 00`

## Motor module (0x30 ↔ 0x22, every ~2 s)
`30→22: 12 03 [state] [?] [rpm hi lo] 00 00 [temperature °C] [load hi lo] 00 [?] 00 00`
- **state**: 88 without heating, 8A with heating (bit 02 = heater on?)
- **rpm**: 2100 without heating, 2700 while heating
- **temperature**: 25–28 at start, rises ~0.6 °C/min while heating (34 → 53)
- **load**: decreases as the laundry dries

## Error codes / warnings
- Not captured on this dryer yet (no 0x57 message seen).
- Electrolux washers (EWX) report alarms with `57 00 [current code] [last code] 00 00`
  (e.g. 0x41 = E40), state 52 = 09 "error". On this dryer, however, state 09 = delayed start paused.
- When an error (E…) or a container warning appears on the display, look for a 0x57 message in the log
  and for changes of byte **b** in message 52.

Reference: github.com/agocsdaniel/esphome_electrolux_macs (EDR FINDINGS.md, EWX FINDINGS.md).
