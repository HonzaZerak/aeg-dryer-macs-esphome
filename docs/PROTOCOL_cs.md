# Sušička AEG T6DBG28SC (EDR16) – protokol MACS (rozluštěno 21.12.2026)

Fyzicky: 9600 Bd, 8E1, invertovaná logika, 5 V. Konektor u panelu (6 pozic zleva):
1 = 14,6 V | 2 = 5 V | 3 = DATA | 4 = GND | 5 = prázdná | 6 = 9 V.

Rámec: `C9 <cíl> <zdroj> <délka> <data…> <XOR všech bajtů>`  (u EDR10 začíná 9C)
ACK: `98 <xor> <xor>`.  Adresy: 22 = hlavní deska, 2A = panel, 30 = invertor motoru („M1IB1602“), 00 = broadcast.

## Panel → deska
| Zpráva | Význam |
|---|---|
| `50 03 [stupeň] 00 [volby] [pomačkání] 00 [odklad] 80 [program] 00` | nastavení programu |
| `51 00 60 00 00 1B 03` | Start |
| `51 00 61` | návrat do výběru programu (po konci) |
| `51 00 62` | Pauza |
| `51 00 7D 0A 01` | otevření dvířek / zapnutí (podle EDR10: 7D = zap/vyp) |

- **stupeň**: 03 K žehlení, 05 Do skříně, 06 Do skříně +, 07 Extra suché (00 = časové sušení)
- **volby (bity)**: 01 Citlivý, 02 Velmi jemné (u Přikrývky výchozí), 08 ?, 80 eco?
- **pomačkání**: 00 nelze (Přikrývka), 01 standardní, 03 +60 min, 04 +90 min
- **odklad**: × 30 min (01 = 30 min … 28 = 20 h)
- **program**: 01 Bavlna Eco, 02 Bavlna, 03 Syntetika, 04 Mix, 05 Velmi jemné, 06 Snadné žehlení,
  07 Ložní prádlo, 08 Přikrývka, 09 Jeans, 0A Sportovní oblečení

## Deska → panel
| Zpráva | Význam |
|---|---|
| `52 03 [stav] [a] 00 [fáze/sucho] 00 00 [b] 40 00` | stav stroje |
| `56 03 00 HH LL` | zbývající čas v min (FFFF = displej vyp) |
| `56 03 01 HH LL` | do odloženého startu × 10 s (posílá se každou minutu) |
| `56 03 04 00 00 KG` | max. náplň × 0,1 kg |
| `56 03 0B 00 00` | ? |
| `55 03 …` | doplňující info k programu (eko údaje?) |
| `5F 03` | heartbeat (každé 3 s, jen zapnutá sušička) |

- **stav**: 01 výběr programu, 02 suší, 03 hotovo, 04 pauza, 08 odložený start (odpočet),
  09 odložený start pozastaven, 0B přerušeno (dvířka otevřena během programu)
- **a = FÁZE** (ověřeno 21.12. 14:02): 01 sušení/ohřev, 02 chlazení, 04 proti pomačkání
- **dosažená suchost** (5. bajt): 00 mokré → 01, 02, 03 K žehlení … 05 Do skříně (ověřeno: konec Přikrývky = 05), 07 Extra suché
  (u EDR10 je na tomto místě „dosažený stupeň usušení“ – pravděpodobné vysvětlení)
- **nutné čištění** (bajt před „b“, ověřeno 14:07): 01 filtr, 02 kondenzátor, 04 nádobka – na konci programu 05 (připomínka)
- **b (bity)**: 01 trvale, 02 = dvířka otevřená (ověřeno).
- **PLNÁ NÁDOBKA** (14:29): deska sama přejde do stavu 04 (bez příkazu z panelu), 7. bajt (po fázi, suchosti, 00) = 01, poslední bajt 40 → 00: `52 03 04 01 00 00 01 00 01 00 00`


## Motor (0x30 ↔ 0x22, každé ~2 s)
`30→22: 12 03 [stav] [?] [otáčky hi lo] 00 00 [teplota °C] [zátěž hi lo] 00 [?] 00 00`
- **stav**: 88 bez topení, 8A s topením (bit 02 = topení?)
- **otáčky**: 2100 bez topení, 2700 při topení
- **teplota**: ráno 25–28, při topení stoupá ~0,6 °C/min (34 → 53)
- **zátěž**: klesá, jak prádlo schne

## Chybové kódy / výstrahy
- U sušičky zatím NEZACHYCENO (žádná zpráva 0x57).
- U pračky Electrolux (EWX) jde alarm zprávou `57 00 [aktuální kód] [poslední kód] 00 00`
  (např. 0x41 = E40), stav 52 = 09 „chyba“. U této sušičky je ale stav 09 = pozastavený odklad.
- Až se na displeji objeví chyba (E…) nebo výstraha nádobky, hledat v záznamu zprávu 0x57
  a změnu bajtu **b** ve zprávě 52.

Zdroj srovnání: github.com/agocsdaniel/esphome_electrolux_macs (EDR FINDINGS.md, EWX FINDINGS.md).
