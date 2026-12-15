# Nimbu: No-Input Mixing Board Utility

**Nimbu** (Hindi for *lemon*, and short for **N**o-**I**nput **M**ixing **B**oard **U**tility) is a portable, 9V battery-powered, 4-channel analog utility mixer and cableless No-Input Mixing Board (NIMB) built entirely from inexpensive, easy-to-source through-hole (THT) parts.

Using switched 3.5mm jacks, Nimbu internally cross-patches two complementary feedback loops (one routed through an active **2-band Baxandall EQ** and the other through an **LED soft-clipped summing bus**) alongside a discrete **Zener avalanche white-noise generator** normalled into Channel 3. This lets you play generative drones, resonant sweeps, percussive noise bursts, and chaotic rhythmic pulses with **zero patch cables**. Plugging external gear into the jacks automatically breaks the internal normals and turns it into a 4-channel utility mixer or dub-style FX feedback loop.

---

## Features

* **Three Modes in One Box:**
  1. **Cableless Pocket NIMB:** Zero cables required. Push up Channel 1 and 2 Gain/Aux faders to ignite self-oscillation, sculpt pitch and timbre with the 2-band EQ, and blend in Channel 3's built-in white noise to trigger, modulate, or add grit to the loops.
  2. **External FX / Dub Feedback Loop:** Patch any guitar pedal or filter from `AUX SEND` back into `CH1 IN` (or any open channel) to inject external processing directly into the feedback path, or plug external audio into `CH3`/`CH4` to collide live instruments with the internal feedback loops.
  3. **4-Channel Analog Mixer:** Plugging cables into `CH1-CH4` disconnects all internal feedback and noise normals for clean utility mixing.
* **Playable Hardware & Feedback Architecture:**
  * **60mm Slide Potentiometers (`SC6080GH`)** for all channel Gain, Aux Send, and Master controls, paired with **9mm vertical rotary pots (`RV09`)** for the 2-band Baxandall EQ.
  * **Normalled Analog White Noise Source (`J3 TN`):** A discrete 6.2V/6.8V Zener avalanche noise generator with a single-transistor common-emitter gain stage (~+38-42 dB) feeds Channel 3 automatically when unplugged.
  * **+20.8 dB (11x) AC Gain per Channel** with 1x DC gain and `VREF`-referenced pots/mute switches for zero DC pot scratch or switch pops.
  * **Latching Mute Push Buttons (`SW1-SW4`):** 6-pin self-locking push buttons (latched IN = muted) let you mute channels cleanly in mixer mode, tap `SW1`/`SW2` in NIMB mode to "ping" and choke feedback oscillations, or chop `SW3` to gate the internal white noise into crisp analog percussion bursts.
  * **Anti-Parallel Red LED Soft Limiter (`D2`, `D3`):** Tames sudden rail-to-rail feedback spikes at ~1.5-1.8V peak while adding warm harmonic saturation and acting as a visual clip indicator.
* **DIY & Budget-PCB Friendly:**
  * Built around **2x TL074** quad op-amps (14-pin DIP), 1x NPN transistor, 1x Zener diode, and standard through-hole passives.
  * Standard 2-layer THT PCB layout with conservative DRC rules (0.25 mm trace/clearance, 0.40 mm min drill, no internal cutouts) for lowest-cost fabrication on services like LionCircuits and JLCPCB.
  * Runs ~30-40 hours on a single 9V battery (~11.6 mA quiescent draw, including ~0.6 mA for the noise stage).

---

## Signal Flow & Circuit Architecture

![Nimbu Signal Flow Diagram](Nimbu_flowchart_15122026.png)

Nimbu uses **3.5mm right-angle switched TRS jacks (`PJ-324` / `PJ-324M`)**, wired for mono TS operation (Tip `T`, Tip-Switch `TN`, and Sleeve `S`; Ring `R` and Ring-Switch `RN` unconnected). Each input jack's normalled tip pin (`TN`) disconnects automatically when a plug is inserted.

### Op-Amp Allocation (`2x TL074`)

| IC Section | Function | Phase | Circuit Details |
| :--- | :--- | :---: | :--- |
| **`U1A`** | Virtual Ground (`VREF`) | N/A | Unity-gain buffer for 100k / 100k + 47µF divider (+4.5V bias rail) |
| **`U1B, U1C, U1D, U2A`** | Channels 1-4 Preamp | 0° | Non-inverting stages (100k feedback, 10k + 10µF series to GND; +20.8 dB AC gain) |
| **`U2B`** | Main Summer & Limiter | 180° | Inverting summer (22k \|\| 100pF) + anti-parallel red LEDs; feeds `CH2 TN` & `MAIN OUT` |
| **`U2C`** | Aux / Feedback Summer | 180° | Inverting summer (100k \|\| 47pF); splits pre-EQ to `AUX SEND` and into `U2D` |
| **`U2D`** | 2-Band Baxandall EQ | 180° | Active Bass (±17.7 dB) & Treble (±16.7 dB) shelves; feeds `CH1 TN` |

### Why Two Feedback Loops Plus White Noise?
* **Loop 1 (`CH1 -> Aux -> U2C -> U2D Baxandall EQ -> CH1`):** Because `U2C` and `U2D` both invert, their net phase shift is **0° (in-phase)**, sustaining immediate tonal oscillation whose frequency shifts across the Bass and Treble controls.
* **Loop 2 (`CH2 -> Main Bus U2B -> CH2`):** Cross-couples a **180° inverted, LED-saturated** path into the mixer, creating sub-harmonics, rhythmic motorboating, compression, and cross-modulated textures when blended with Channel 1.
* **Normalled Noise (`Zener D4 -> Q1 -> CH3`):** Feeds analog white noise directly into Channel 3 via a rail-isolated (`470Ω` + `10µF`) discrete stage. Blending `RV6` (Ch 3 Aux) into the Baxandall EQ naturally ignites feedback loops, destabilizes phase-cancellation nulls, and produces filtered wind sweeps; tapping `SW3` turns it into a crisp noise percussion source.

---

## Bill of Materials (BOM)

### Semiconductors & ICs
| Qty | Reference | Part | Package / Footprint | Notes |
| :---: | :--- | :--- | :--- | :--- |
| 2 | `U1, U2` | **TL074** Quad JFET Op-Amp | `DIP-14_W7.62mm` | Use 14-pin sockets to audition pin-compatible quads (e.g., LM324 for lo-fi grit) |
| 1 | `Q1` | **NPN BJT** (`2N3904`, `BC547B/C`, `BC549C`, or `2N5088`) | `TO-92_Inline` | Common-emitter noise preamp; verify E-B-C vs. C-B-E pinout for your chosen transistor |
| 1 | `D1` | **1N5819** (or `1N5817`) | `DO-41` THT | Reverse-polarity protection Schottky diode |
| 2 | `D2, D3` | **Red LED** (3mm or 5mm) | `LED_D3.0mm` / `D5.0mm` | Anti-parallel soft-clipping diodes on Main Bus |
| 1 | `D4` | **6.2V or 6.8V 500mW Zener Diode** | `DO-35` THT | `BZX55C6V2`, `BZX55C6V8`, or `1N5234B`; 500mW glass types break down noisier than 1W parts and stay active down to a ~7V battery |

### Potentiometers (11 Total)
| Qty | Reference | Value | Taper | Form Factor / Footprint | Role |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 4 | `RV1, RV3, RV5, RV7` | **A50k** *(or **A10k**)* | Log | 60mm Slide Pot (`SC6080GH`) | Channel 1-4 Input Gain |
| 4 | `RV2, RV4, RV6, RV8` | **A50k** *(or **A10k**)* | Log | 60mm Slide Pot (`SC6080GH`) | Channel 1-4 Aux / Feedback Send |
| 1 | `RV9` | **A10k** | Log | 60mm Slide Pot (`SC6080GH`) | Master Output Volume |
| 2 | `RV10, RV11` | **B100k** | Linear | 9mm Vertical Rotary (`RV09` / Alpha RD901F) | Baxandall Bass (`RV10`) & Treble (`RV11`) |

> **Single-Value Pot Tip (All-10k BOM):**
> You can swap `RV1-RV8` from `A50k` to standard **`A10k`** (or `B10k`) with **zero resistor/capacitor changes**. If you also want `RV10` and `RV11` to be **`B10k`**, scale the Baxandall EQ passives by 10x: change `R31, R36` (`15k -> 1.5k`), `R32, R33` (`2.2k -> 330Ω`), `C17, C18` (`22nF -> 220nF`), and `C16` (`4.7nF -> 47nF`).

### Capacitors
| Qty | Reference | Value | Type / Footprint |
| :---: | :--- | :--- | :--- |
| 1 | `C1` | **100µF / 16V** | Polarized Electrolytic (`CP_Radial_D6.3mm_P2.50mm`) |
| 1 | `C2` | **47µF / 16V** | Polarized Electrolytic (`CP_Radial_D6.3mm_P2.50mm`) |
| 9 | `C5, C7, C9, C12, C14, C19, C20, C21, C24` | **10µF / 16V** | Polarized Electrolytic (`CP_Radial_D5.0mm_P2.00mm`) *(swap `C24` to 47µF for fuller low-end noise)* |
| 6 | `C4, C6, C8, C11, C22, C23` | **1µF** | Box Film (`C_Rect_L7.2mm_W2.5mm_P5.00mm`) |
| 2 | `C3, C10` | **100nF** | Ceramic / Film (`P5.00mm`), IC power decoupling |
| 2 | `C17, C18` | **22nF** | Film / Ceramic (`P5.00mm`), Baxandall Bass |
| 1 | `C16` | **4.7nF** | Film / Ceramic (`P5.00mm`), Baxandall Treble |
| 1 | `C13` | **100pF** | Ceramic (`P5.00mm`), Main Bus stability |
| 1 | `C15` | **47pF** | Ceramic (`P5.00mm`), Aux Bus stability |

### Resistors (1/4W Axial THT)
| Qty | Reference | Value | Role |
| :---: | :--- | :--- | :--- |
| 2 | `R29, R38` | **470Ω** | Main Output short-circuit protection (`R29`) & noise stage rail isolator (`R38`) |
| 8 | `R4, R10, R16, R22, R28, R34, R37, R42` | **1kΩ** | Op-amp input series resistors, jack output isolation, noise output isolation (`R42`) |
| 3 | `R32, R33, R44` | **2.2kΩ** | Baxandall Treble network (`R32, R33`) & noise transistor emitter resistor (`R44`) |
| 5 | `R5, R11, R17, R23, R41` | **10kΩ** | Channel gain divider bottom resistors (4x) & noise collector load (`R41`) |
| 2 | `R31, R36` | **15kΩ** | Baxandall Bass network |
| 7 | `R7, R13, R19, R25, R26, R39, R43` | **22kΩ** | Main summing resistors (4x), Main Bus feedback (`R26`), Zener bias (`R39`), noise base bias (`R43`) |
| 4 | `R8, R14, R20, R24` | **47kΩ** | Aux summing resistors (4x) |
| 13 | `R1-R3, R6, R9, R12, R15, R18, R21, R27, R30, R35, R40` | **100kΩ** | `VREF` divider (2x), input/output pulldowns (5x), channel & Aux feedback (5x), noise base bias (`R40`) |

### Jacks, Switches & Hardware
| Qty | Reference | Part | Notes |
| :---: | :--- | :--- | :--- |
| 6 | `J1-J6` | **3.5mm Right-Angle Switched TRS Jack (`PJ-324` / `PJ-324M`)** | `CH1-CH4 IN`, `AUX SEND`, `MAIN OUT` (Tip, Tip-Switch, Sleeve used; `J5`/`J6` `TN` left unconnected) |
| 4 | `SW1-SW4` | **6-Pin Self-Locking Push Button (DPDT)** | Channel 1-4 Mute / Ping (one pole wired so latched IN = muted; unused pins left unconnected) |
| 1 | `BT1` | **9V Battery Snap Clip** | With optional inline SPST power switch (`SW_PWR`) |
| 4 | `H1-H4` | **M3 Mounting Holes** | 3.2 mm corner mounting holes |

---

## Build & Tuning Notes

1. **First Power-Up Check:** Before inserting `U1` and `U2` into their sockets, connect a 9V battery and verify `+9V` on Pin 4 and `GND` on Pin 11 of both IC sockets. Install `U1` and confirm `VREF` measures **~4.5V**. On the noise stage, `Q1`'s collector should bias near **~4.4-4.8V DC**.
2. **Baxandall Pot & Fader Orientation:** Ensure `Pin 3` (CW) faces `EQ_IN` and `Pin 1` (CCW) faces `EQ_OUT` on both `RV10` and `RV11` so turning clockwise boosts Bass and Treble. All 9 `SC6080GH` faders are oriented vertically so sliding upward increases level.
3. **Shaping the Noise Tone:** `C24` = `10µF` gives a bright, airy hiss (~200 Hz roll-off); swap to `47µF` for full-range white noise down to ~55 Hz. For darker, snare-like or tape-rumble noise, solder an optional `4.7nF` or `22nF` capacitor from `Q1`'s collector to `GND`.
4. **Lowering the NIMB Pitch Range:** If you prefer deeper sub-bass drones and slower rhythmic clicks over high-pitched sine whistles, double the Baxandall EQ capacitors (`22nF -> 47nF` and `4.7nF -> 10nF`).
5. **Headphone Monitoring:** `MAIN OUT` is sized for line-level inputs (audio interfaces, mixers, guitar amps, portable speakers). Driving low-impedance (32Ω) headphones directly will be quiet unless followed by a small headphone buffer.

---

## License

This project is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)**. You are free to share, build, adapt, and remix this design for non-commercial purposes, provided you give appropriate credit and distribute your contributions under the same license.
