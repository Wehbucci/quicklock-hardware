# QuickLock harness PCB, rev 1 (schematic)

Status: **v1.1: ERC 0 violations; DRC 0 errors, 0 unconnected, 0 schematic mismatches. JLCPCB
order files are in `harness-pcb/fab/`. See §11 for what changed and what to check when ordering.**
KiCad 10 project: `harness-pcb/`. Layout details are in §10.

Scope of rev 1: everything the breadboard prototype does, plus battery, charging and
fuel gauge, on one board. **No solenoid lock** (spare GPIOs and a VSYS rail are broken out
on J6 so it can be added later without a respin of the core).

Sources this is based on: `QuickLock-Harness-FW` (`main`, pin assignments in
`imu/imu_hal.c`, `belt_detection/`, `alarm/`, `led/`), the *Detailed Design and Project
Timeline* report (sections 3.2, 3.3, 3.6), and `QuickLock parts - Sheet1.pdf`.

---

## 1. What is on the board

```
 USB-C ──ESD──┬── CH340C ── auto-program (DTR/RTS → EN/IO0) ──┐
   (5V,D±)    │                                               │
              ├── TP4056 (800 mA) ── VBAT ── DW01A + 2×AO3400A ── 1S LiPo (JST-PH)
              │                       │  └── MAX17048 fuel gauge (I2C 0x36)
              └── B5819W ──┐          │
                           ├── VSYS ◄─┘ (AO3401A load-share: cell disconnected while USB present)
                           │
            SW1 / VBUS / PWR_HOLD ──OR──► RT9080 3V3 LDO ──► ESP32-WROOM-32E
                           │                                  ├─ ICM-42670-P IMU (I2C 0x68, INT1→IO34, INT2→IO4)
                           │                                  ├─ strap loop jack PJ-320D (→ IO39)
                           │                                  ├─ R/G/B status LEDs, PAIR button
                           └── MT3608 boost (12.6 V, EN=IO17) ─► SFM-20B buzzer via AO3400A (PWM IO16)
```

One USB-C port does both charging and programming/serial monitor, like the devkit.
`idf.py flash monitor` works unchanged (auto-reset/boot circuit copied from ESP32-DevKitC).

## 2. Changes from the design document (and why)

| Design doc / prototype | Rev 1 PCB | Why |
|---|---|---|
| MPU-6050 (GY-521) | **ICM-42670-P** | MPU-6050 is **obsolete** and ~$21/chip at JLCPCB. ICM-42670-P is TDK's current low-cost 6-axis part ($2.16), same I2C address 0x68, exact 100 Hz ODR, hardware wake-on-motion. **Needs an `imu_hal.c` port** (see §4). |
| MCP1700-3302 LDO (250 mA) | **RT9080-33** (600 mA, 2 µA Iq) | ESP32 RF calibration/TX peaks exceed 250 mA; Espressif asks for ≥500 mA. RT9080 keeps the low-Iq argument of §3.6.4. |
| TP4056 module, charge-complete only valid when idle | TP4056 **+ load-sharing** (D3 + Q2) | The "three-component load-sharing circuit" from §3.6.2, built in from the start: USB powers the system, the cell only sees charge current, so termination and STDBY work while the unit runs. |
| FS8205A dual FET | **2× AO3400A** back-to-back | Same DW01A topology (~30 mΩ each, ~2.5 A trip). No stock KiCad symbol matched the FS8205A pinout, and AO3400A is a JLC basic part already used for the buzzer (no extra fee). |
| XL6009 module + BOOST_EN | **MT3608** on board, EN = IO17 | Same firmware semantics: BOOST_EN=0 → buzzer runs at ≈VSYS (Tier 2 / chirps), BOOST_EN=1 → 12.6 V (Tier 3). XL6009 needs ≥5 V in; MT3608 runs from a 3 V cell. |
| Single on-board LED (IO2) | **Red (IO2) / Green (IO25) / Blue (IO26)** 0805 LEDs | Red stays on IO2 so the current LED task works as-is. Discrete LEDs because the 6-pin RGB part's pinout did not match any stock symbol. Put a light pipe over all three. |
| CHRG/STDBY to GPIO | Same, **plus hardware LEDs** | F30 works even with no firmware (LEDs powered from 3V3, which is forced on whenever USB is plugged in). |
| "Power switch" (F34) | SW1 + **PWR_HOLD (IO23)** | LDO enable = SW1 OR VBUS OR PWR_HOLD. Firmware drives PWR_HOLD high while armed, so **flipping the switch cannot silence an armed unit**; power drops once it disarms. |
| — | PAIR button (IO27), RESET, BOOT | `ble_task_enter_pairing_mode()` finally gets its physical button (replaces the console `pair`). |
| — | J6 expansion header | 3V3, VSYS, I2C, IO5/IO18/IO19: future solenoid driver, or a GY-521 fallback if the new IMU gives trouble. |

## 3. ESP32 pin map

Unchanged from the prototype (no firmware edits needed):

| GPIO | Function | Notes |
|---|---|---|
| 21 / 22 | I2C SDA / SCL | 4.7 kΩ external pull-ups; IMU 0x68 + gauge 0x36 |
| 34 | IMU INT1 | push-pull active-high (100 kΩ pull-down until configured) |
| 39 | BELT_SENSE | 10 kΩ pull-up, 1 kΩ + 10 nF filter, ESD diode at the jack |
| 16 | BUZZER_PWM | gate of Q5 (low-side buzzer switch) |
| 17 | BOOST_EN | MT3608 EN, 100 kΩ pull-down (boost off during boot) |
| 2 | LED red | |
| 1 / 3 | UART0 to CH340C | |

New:

| GPIO | Function | Notes |
|---|---|---|
| 25 / 26 | LED green / blue | |
| 27 | PAIR button | active low, 10 kΩ pull-up |
| 35 | CHRG_N (TP4056) | low = charging |
| 36 | STDBY_N (TP4056) | low = charge complete |
| 33 | VBUS_DET | 68k/100k divider, high when USB present (read as digital) |
| 32 | FG_ALRT_N (MAX17048) | open-drain alert, set ATHD to 20 % (F28), then 5 % (F31) |
| 23 | PWR_HOLD | drive high while armed |
| 4 | IMU INT2 | RTC-capable: wake-on-motion from deep sleep (§3.3.4) |
| 12–15 | JTAG (J7, not fitted) | ESP-Prog 10-pin pinout |
| 5 / 18 / 19 | J6 spare | IO5 is a strap pin: nothing on J6 may pull it low at boot |

Every usable GPIO on the WROOM-32E (26 of 26; GPIO6–11 belong to the flash) is now assigned.
Anything new, such as the lock solenoid, goes on J6 (IO5/18/19), or reuses the JTAG pins if JTAG is never fitted.

## 4. Firmware work this board needs

1. **`imu/imu_hal.c` → ICM-42670-P.** Same address (0x68); WHO_AM_I is 0x67 (the code already tolerates a mismatch). Configure 100 Hz ODR, ±4 g, ±500 dps, ~44 Hz LPF, INT1 data-ready, **push-pull active-high**. **Until this lands, motion detection fails silently:** the current MPU-6050 code should get an answer at 0x68, pass the self-test and let the unit arm, but the ICM-42670-P stays asleep and never raises INT1. The belt loop still works. (From reading the code and datasheet; not bench-tested.) Planned for a separate firmware branch.
2. **`battery_status_task.c`**: read SOC from MAX17048 (0x36, register 0x04) instead of the hard-coded `22`; use ALRT on IO32.
3. **`led_task.c`**: RGB states; read CHRG_N/STDBY_N/VBUS_DET for F30.
4. **PAIR button** on IO27 → `ble_task_enter_pairing_mode()`.
5. **PWR_HOLD**: set high in `security_armed_quiet()`, low in `security_disarm()`.

## 5. Power notes

- **USB plugged in:** VSYS ≈ 4.65 V from USB; the cell is isolated and charges at 800 mA (R3 = 1.5 kΩ, 0.8C per §3.6.2, ~1.7 h to full). 3V3 is forced on.
- **On battery:** VSYS = cell through Q2 (~60 mΩ). The LDO starts dropping out below ~3.45 V cell at ~250 mA radio peaks, which is where low-battery behaviour already applies.
- **Switched off, no USB:** a few tens of µA (MAX17048 shuts down once I2C sits low for 2.5 s, DW01A ~3 µA, boost feedback divider ~16 µA, diode leakage). That's years on a 1000 mAh cell.
- Total USB draw while charging and running is ~1 A. A bare laptop USB-C port only guarantees 500 mA; if that is a problem, R3 = 2.4 kΩ gives 500 mA (~2.5 h charge, still inside F27).

## 6. Bill of materials

All parts are JLCPCB-assemblable and in stock as of 2026-11-27. The `LCSC` field is set on
every symbol, so KiCad's JLC BOM export picks the numbers up directly.

| Refs | Qty | Value | Footprint | LCSC | JLC lib | Unit $ | Line $ |
|---|---|---|---|---|---|---|---|
| C1, C2, C8, C15, C18 | 5 | 10uF 25V 0805 | C_0805_2012Metric | C15850 | basic | 0.0307 | 0.154 |
| C3, C4, C9, C10, C12 | 5 | 100nF | C_0603_1608Metric | C14663 | basic | 0.0048 | 0.024 |
| C5, C7, C16 | 3 | 22uF 25V | C_1206_3216Metric | C12891 | basic | 0.0903 | 0.271 |
| C6, C11 | 2 | 1uF | C_0603_1608Metric | C15849 | basic | 0.0136 | 0.027 |
| C13 | 1 | 2.2uF | C_0603_1608Metric | C23630 | basic | 0.0080 | 0.008 |
| C14, C17 | 2 | 10nF | C_0603_1608Metric | C57112 | basic | 0.0042 | 0.008 |
| D1, D10 | 2 | LED red | LED_0805_2012Metric | C84256 | basic | 0.0133 | 0.027 |
| D2, D11 | 2 | LED green | LED_0805_2012Metric | C2297 | basic | 0.0164 | 0.033 |
| D12 | 1 | LED blue | LED_0805_2012Metric | C965817 | ext | 0.0078 | 0.008 |
| D3, D6, D7 | 3 | B5819W | D_SOD-123 | C64885 | pref | 0.0196 | 0.059 |
| D4, D5 | 2 | BAT54C | SOT-23 | C22466350 | pref | 0.0168 | 0.034 |
| D8 | 1 | H3V3HD3U (ESD) | D_SOD-323 | C20615801 | pref | 0.0254 | 0.025 |
| J1 | 1 | USB-C HRO TYPE-C-31-M-12 | USB_C_Receptacle_HRO_TYPE-C-31-M-12 | C165948 | ext | 0.1872 | 0.187 |
| J2 | 1 | JST-PH 2P S2B-PH-SM4-TB | JST_PH_S2B-PH-SM4-TB | C295747 | ext | 0.2038 | 0.204 |
| J4 | 1 | 3.5 mm jack PJ-320D-4A | Jack_3.5mm_..._PJ-320D-4A | C95562 | ext | 0.1218 | 0.122 |
| L1 | 1 | 10uH FNR4030S100MT | L_Changjiang_FNR4030S | C167879 | ext | 0.0473 | 0.047 |
| Q1, Q5, Q6 | 3 | AO3400A | SOT-23 | C20917 | basic | 0.0779 | 0.234 |
| Q2 | 1 | AO3401A | SOT-23 | C15127 | basic | 0.0822 | 0.082 |
| Q3, Q4 | 2 | MMBT3904 | SOT-23 | C7420353 | pref | 0.0113 | 0.023 |
| R1, R2 | 2 | 5.1k | R_0603 | C23186 | basic | 0.0015 | 0.003 |
| R3 | 1 | 1.5k | R_0603 | C22843 | basic | 0.0020 | 0.002 |
| R4, R5, R10, R16–R19, R23, R27, R32 | 10 | 10k | R_0603 | C25804 | basic | 0.0017 | 0.019 |
| R6, R7, R9, R11, R28 | 5 | 1k | R_0603 | C21190 | basic | 0.0015 | 0.008 |
| R8, R25 | 2 | 100 | R_0603 | C22775 | basic | 0.0017 | 0.003 |
| R12, R14, R15, R24, R26 | 5 | 100k | R_0603 | C25803 | basic | 0.0026 | 0.013 |
| R13 | 1 | 68k | R_0603 | C23231 | basic | 0.0016 | 0.002 |
| R20, R21 | 2 | 4.7k | R_0603 | C23162 | basic | 0.0018 | 0.004 |
| R22 | 1 | 200k | R_0603 | C25811 | basic | 0.0019 | 0.002 |
| R29 / R30 / R31 | 3 | 150 / 47 / 33 | R_0603 | C22808 / C23182 / C23140 | basic | ~0.002 | 0.006 |
| SW1 | 1 | Power slide JS102011SAQN | SW_SPDT_CK_JS102011SAQN | C221660 | ext | 0.8555 | 0.856 |
| SW2–SW4 | 3 | RESET / BOOT / PAIR | SW_Push_1P1T_XKB_TS-1187A | C318884 | basic | 0.0197 | 0.059 |
| U1 | 1 | USBLC6-2SC6 | SOT-23-6 | C2687116 | ext | 0.0479 | 0.048 |
| U2 | 1 | TP4056 | SOIC-8-1EP (thermal vias) | C725790 | ext | 0.0771 | 0.077 |
| U3 | 1 | DW01A | SOT-23-6 | C351410 | ext | 0.0533 | 0.053 |
| U4 | 1 | MAX17048G+T10 | DFN-8-1EP 2x2 | C2682616 | ext | 1.9470 | 1.947 |
| U5 | 1 | RT9080-33GJ5 | SOT-23-5 | C841192 | ext | 0.1198 | 0.120 |
| U6 | 1 | CH340C | SOIC-16 | C84681 | ext | 0.5458 | 0.546 |
| U7 | 1 | ESP32-WROOM-32E-N4 | ESP32-WROOM-32E | C701341 | ext | 3.7644 | 3.764 |
| U8 | 1 | ICM-42670-P | LGA-14 3x2.5 | C3288646 | ext | 2.1584 | 2.158 |
| U9 | 1 | MT3608 | SOT-23-6 | C84817 | ext | 0.0546 | 0.055 |

Hand-fitted or not fitted: J3 buzzer header (or solder the leads), J6 expansion header,
J5 external loop header (DNP), J7 JTAG (DNP), JP1 solder jumper (open), test points TP1–TP8, M2 holes.

**Cost:** components **$11.32 USD per board**. A JLC economic-PCBA order of 5 boards is
about **$24 USD/board** including PCB, setup, stencil and 15 extended-part fees
(~$18/board for 10), before shipping. Off-board parts you already own: the 1000 mAh cell and
the SFM-20B buzzer. This is well inside the $50 PCB target.

## 7. Decisions

Settled:
- **IMU:** ICM-42670-P (needs the HAL port).
- **Stack-up:** 2-layer.
- **Edges:** USB-C on a long edge, overhanging; strap jack on a short edge.
- **Antenna:** overhangs the board edge.

Still open:
1. **Power switch placement.** Recessed/inside the enclosure, or on the outside? (PWR_HOLD covers the "thief flips the switch" case either way, once firmware uses it.)
2. **Alarm voltage.** 12.6 V is a starting point for ≥90 dB @ 1 m (F11). Measure with the real buzzer. R22 = 300k gives 18.6 V; stay ≤20 V for C16's 25 V rating.

## 8. Known caveats and things to verify

- **Battery polarity:** Amazon JST-PH packs are not consistently wired. Check red = pin 1 (VBAT) before plugging in. There is no reverse-polarity protection on the cell.
- **Symbol stand-ins** (pin numbers verified against datasheets and the bound PCB pads):
  - U4 MAX17048 uses a numbered 9-pin placeholder, since no stock symbol exists.
  - U8 uses the TDK IIM-42652 symbol (same LGA-14 numbering).
  - U5 uses the AP2204K symbol (same SOT-23-5 pinout).
  - The SOT-23 transistors use generic GSD/BEC symbols.
- **ICM-42670-P land pattern** uses KiCad's ST-style LGA-14 (TDK's part is pin-compatible with the LSM6DS family). Compare it against TDK's recommended land pattern before ordering.
- **Blue LED** has only ~0.1–0.5 V of headroom at 3.3 V, so it will be dim. Tune R31 at bring-up.
- **Strap jack** is a 4-pole PJ-320D. A 3-pole TRS plug's sleeve bridges R2+S, which are tied together, so the existing plug works.
- **ESP32 erratum 3.11:** GPIO36/39 can glitch when ADC/Wi-Fi power up. The belt task's 40 ms re-check already filters this. Read VBUS_DET (IO33) as a digital input, not via the ADC.
- **TP4056 dissipates ~1 W while charging.** Give its exposed pad a solid copper pour with the footprint's thermal vias.

## 9. Next steps

1. Team review of the schematic and the layout in KiCad (see §10 for what to look at first).
2. Done in v1.1: silkscreen tidied, JLC gerbers/BOM/CPL generated (§11).
3. Bring-up order: USB/CH340 + 3V3 rail → flash existing firmware → belt loop, buzzer, LEDs → charger/gauge → IMU after the HAL port.

## 10. Layout (rev 1)

**Board:** 86 × 52 mm, 2-layer, 1.6 mm, 4× M2 holes inset 3.5 mm. GND poured on both layers.
The board fits inside the design-doc enclosure envelope (102 × 76 mm).

| Edge | Parts |
|---|---|
| Top (long) | USB-C (J1), shell 0.7 mm past the edge; PAIR (SW4) and RESET (SW2); a row of 5 LEDs (charge red/green, status R/G/B) for one light-pipe window |
| Left (short) | 3.5 mm strap jack (J4), barrel ~2 mm past the edge; power slide switch (SW1), lever out; expansion header (J6) |
| Right (short) | ESP32-WROOM-32E with its PCB antenna overhanging ~6 mm. The board edge sits exactly where the antenna starts, so there is no copper under or beside the antenna (Espressif's preferred option). |
| Bottom (long) | Battery JST-PH (J2), mouth outward; boost + buzzer driver; buzzer header (J3); BOOT (SW3) |

The IMU sits mid-board, away from the boost inductor. The USB-UART (CH340C) sits next to the USB connector to keep D+/D− short.

**Routing:** Freerouting completed all connections.
- Tracks: signals at 0.2 mm; VBUS/VBAT/BAT_N/protection FETs/VSYS/+3V3/boost switch node at 0.3 mm (good for the 0.8 A charge current).
- Clearance: 0.15 mm, needed for the IMU's 0.5 mm-pitch LGA. JLC's 2-layer minimum is 0.127 mm.
- A 0.6 mm no-track strip runs inside every board edge.

**DRC status:**
- 0 errors, 0 unconnected, 0 schematic parity issues (v1.1).
- The minimum through-hole rule is now 0.2 mm, for the thermal vias in the stock ESP32 and TP4056 footprints.
- 8 silkscreen warnings remain: the USB and strap-jack outlines, which overhang the edge on purpose.

**Review these first (autorouted board):**
- Some long signal runs cross the board (e.g. BELT_SENSE, DTR/RTS, EN). They're fine for these slow signals, but are worth tidying.
- Check the TP4056's exposed-pad copper and add a few extra GND vias near it for heat (~1 W while charging).
- GND stitching vias were added in v1.1. Re-run DRC with "refill all zones" after any routing change.
- J7 (JTAG) is behind solder jumper JP1 (open). The ESP-Prog drives its own VDD on pin 1 at 3.3 V or 5 V, so only bridge JP1 if your probe needs a reference voltage.
- Probe pads: TP1 VBAT, TP2 VSYS, TP3 3V3, TP4 BOOST, TP5 GND, TP6 BELT_SENSE, TP7 BUZZER_PWM, TP8 IMU_INT1.

## 11. v1.1 changes and ordering

**Changed from v1**

| Change | Why |
|---|---|
| C18 (10 µF) added beside U2 | The TP4056's nearest input capacitor was 19 mm away |
| R11 10 kΩ → 1 kΩ | Turns Q2 on about 10× faster when USB is unplugged, shortening a dip on VSYS |
| 103 GND stitching vias (there were 6) | About half the ground pour was cut off by routing and dropped; it now covers about 5,830 mm² (was 4,700) |
| + / − marks at J2 and J3, battery warning on the back | There is no reverse-polarity protection on the cell |
| No copper pour under the IMU on the back layer | TDK layout guidance (AN-000393) |
| J5 and J7 flagged "do not populate" | They were only labelled DNP |
| Labels moved off pads; 0.2 mm minimum hole rule | Clears the DRC noise |
| "Power" net class stored as patterns | KiCad 10 deleted the old assignments when it closed |

**Files in `harness-pcb/fab/`:** `gerbers_JLCPCB.zip`, `BOM_JLCPCB.csv`, `CPL_JLCPCB.csv`, and
`placement_reference_top.png` for comparing against JLCPCB's preview. Regenerate all of them after any board change.

**Order settings:** 2 layers, 1.6 mm, 1 oz, assemble top side, quantity 5. Turn on "Confirm Parts Placement".

**Check before paying**
1. **Part rotation.** The CPL uses community rotation corrections that could not be checked against JLCPCB's own
   library. In the preview, compare pin 1 on U1–U9, Q1–Q6 and D3–D8, and the direction of J1, J2, J4 and SW1,
   with `placement_reference_top.png`.
2. **Overhanging parts.** J1, J4, SW1 and U7 pass the board edge, and JLCPCB's terms ask for 2.5 mm from part body
   to edge. Ask support to confirm, or accept edge rails if they add them.
3. **Battery polarity.** Measure the pack: red must reach the pad marked +.
4. **Not assembled by JLCPCB:** J3 and J6 (hand-solder), J5 and J7 (leave empty).

**Cost in CAD** (1 USD = 1.4364 CAD on 2026-12-23, using the prices from 2026-11-27 above): parts about $16;
assembled about $35 per board for 5, before shipping and tax. Staying with the MPU-6050 would add about $27 per board.
