<h1>
  <img src="https://veltolab-zone.b-cdn.net/icon-chip.svg" alt="" width="28" height="28" />
  M.2 Key E GPIO Dev Module (STM32H7R3)
</h1>

> **Status:** Revision 1.1 (bring-up prototype). Schematic and PCB layout are complete, SPICE-validated, and awaiting initial hardware tests. Rev 1.1 is intentionally built as an oversized testbed to validate the core circuitry and USB 2.0 High-Speed link; once proven, the design will be shrunk down to a standard M.2 Key E 2230 footprint.

This compact development board turns a spare M.2 Key E slot into a high-speed I/O controller powered by the 32-bit **STM32H7R3V8T6** microcontroller (Arm Cortex-M7 running at up to **600 MHz**). Normally reserved for Wi-Fi and Bluetooth cards on mini PCs and SBCs, the slot can instead host a capable microcontroller with a **USB 2.0 High-Speed (480 Mbps)** link, 16 MB of external Flash, and **31 GPIO lines** broken out to standard `2.54 mm` pin headers.

The project was built for robotics as a practical alternative to Jetson Orin Nano setups. Rather than being tied to a pricey SBC with tight RAM limits, you can pair this module with a mini PC running an **AMD Ryzen Z2 Go** or **Z1 Extreme** — coming in cheaper overall while giving you plenty of memory headroom for demanding algorithms. It makes for a clean split of responsibilities inside a single enclosure: the microcontroller handles motion control and hard real-time tasks, leaving the host PC free to crunch computer vision, path planning, and other compute-heavy workloads.

## Hardware Overview

The module runs on an STM32H7R3V8T6 (LQFP-100) — a 600 MHz Cortex-M7 MCU with a hardware FPU and DSP extensions. On-chip memory comprises 620 KB of SRAM and just 64 KB of internal Flash, supplemented by an external 16 MB (128 Mbit) `W25Q128JVS` QSPI NOR Flash sitting on the dedicated `XSPIM_P1` bus. Because the MCU supports XiP (Execute-in-Place), firmware can run straight out of external memory without a hitch.

The board routes two independent USB ports. **USB OTG High-Speed (480 Mbps)** runs straight to the **M.2 Key E edge connector (`J1`)**, protected by ESD array `U2` with slot power monitored in hardware via `PM8`. The second port — **USB OTG Full-Speed (12 Mbps)** — is broken out to a **USB Type-C receptacle (`J4`)**. It has its own ESD protection (`U4`, with its `VBUS` pin tied to `/VBUS_5V`), a dedicated unidirectional `5 V` TVS diode (`D2`), an RC hot-plug damping network (`C33`/`R15`), `5.1 kΩ` `CC1/CC2` pull-downs, `VBUS` sensing on `PM14`, and works directly with ST's built-in **USB DFU** bootloader.

Power can be drawn either from the M.2 slot or from USB-C, selected via jumper `J5`. For USB operation, an on-board `TPS62A02PDDC` synchronous buck converter steps `5 V` down to `3.3 V` at up to 2 A. Headers `J6` and `J7` expose 31 GPIO pins covering high-speed `SPI` (up to 133 MHz), `I2C`, `I3C`, `USART`, `UART`, `FDCAN`, `PWM` timer channels, and 12-bit `ADC` inputs. For flashing and basic debugging, the board also includes a dedicated 5-pin `SWD` header (`J3`), a `BOOT0` jumper (`J2`), a current-limited hardware reset button (`SW1`), and a user LED (`D1`) tied to `PB5`.

<img src="https://veltolab-zone.b-cdn.net/m2_gpio_devmodule.svg" alt="Module schematic" width="720" />
<table>
  <tr>
    <td align="center">
      <img src="https://veltolab-zone.b-cdn.net/m2_rev1_frontview.png" width="350" alt="Top view of the PCB" />
      <br />
    </td>
    <td align="center">
      <img src="https://veltolab-zone.b-cdn.net/m2_rev1_backview.png" width="350" alt="Bottom view of the PCB" />
      <br />
    </td>
  </tr>
</table>

---

## Pinout

### Power Source Selection — `J5` (1×3, 2.54 mm)

| Pin | Net | Function |
| :---: | :--- | :--- |
| **1** | `M2_3V3` | `3.3 V` rail from the M.2 slot |
| **2** | `+3.3V` | Main board power rail (centre pin) |
| **3** | `USB_3V3` | `3.3 V` rail from the on-board DC-DC converter (USB-C) |

Fit the jumper across pins **1–2 (`M.2`)** to power the module from the M.2 Key E slot, or across **2–3 (`USB`)** to run off the USB Type-C port. If you're powering the board from a cheap ST-LINK clone over `J3`, pull the jumper off `J5` altogether so the two supplies don't end up fighting each other.

---

### SWD Debug Header — `J3` (1×5, 2.54 mm)

| Pin | Label | Net / MCU Pin | Description |
| :---: | :---: | :--- | :--- |
| **1** | `3V3` | `+3.3V` | Target voltage reference (`VTREF`) |
| **2** | `GND` | `GND` | Ground |
| **3** | `DIO` | `PA13` (pin 64) | SWDIO |
| **4** | `CLK` | `PA14` (pin 65) | SWCLK |
| **5** | `RST` | `NRST` (pin 7) | Hardware reset |

---

### Boot Mode — `J2` (`BOOT0`, 1×2, 2.54 mm)

With the jumper removed, `BOOT0` is pulled to ground through `R1` (`10 kΩ`), and the MCU boots user firmware from Flash at `0x0800 0000`. Bridging the header pulls `BOOT0` up to `+3.3V` and launches ST's built-in system bootloader, letting you flash the board over **USB DFU** via the USB-C port (`J4`).

---

### GPIO Header — `J6` (2×10, 2.54 mm)

| Pin (Odd) | Label | Signal | Primary Functions | Primary Functions | Signal | Label | Pin (Even) |
| :---: | :---: | :--- | :--- | :--- | :--- | :---: | :---: |
| **1** | `3V` | `+3.3V` | 3.3 V power | Ground | `GND` | `G` | **2** |
| **3** | `3V` | `+3.3V` | 3.3 V power | Ground | `GND` | `G` | **4** |
| **5** | `5` | `PA4` | SPI1/3/6_NSS, ADC1_IN18 | Ground | `GND` | `G` | **6** |
| **7** | `7` | `PA5` | SPI1/6_SCK, TIM2_CH1, ADC2_IN18 | TIM2/5_CH1, UART4_TX, ADC12_IN0 | `PA0` | `8` | **8** |
| **9** | `9` | `PA6` | SPI1/6_MISO, TIM3_CH1, ADC12_IN3 | TIM2/5_CH2, UART4_RX, ADC12_IN1 | `PA1` | `10` | **10** |
| **11** | `11` | `PA7` | SPI1/6_MOSI, TIM3_CH2, ADC12_IN7 | TIM2/5_CH3, USART2_TX, ADC12_IN14 | `PA2` | `12` | **12** |
| **13** | `13` | `PB0` | TIM3_CH3, SPI1_SCK, ADC12_IN9 | TIM2/5_CH4, USART2_RX, ADC12_IN15 | `PA3` | `14` | **14** |
| **15** | `15` | `PB1` | TIM3_CH4, FDCAN2_TX, ADC12_IN5 | ADC12_IN10 | `PC0` | `16` | **16** |
| **17** | `17` | `PB2` | SPI3_MOSI, SAI1_SD_A | SPI2_MOSI, ADC12_IN11 | `PC1` | `18` | **18** |
| **19** | `19` | `PA15` | JTDI*, TIM2_CH1, SPI1/3/6_NSS | MCO1, TIM1_CH1, I2C3_SCL | `PA8` | `20` | **20** |

*\*Out of reset, `PA15` has an internal pull-up to `+3.3V` (approx. 40 kΩ) enabled by default, which remains active until JTAG is disabled in firmware.*

---

### GPIO Header — `J7` (2×10, 2.54 mm)

| Pin (Odd) | Label | Signal | Primary Functions | Primary Functions | Signal | Label | Pin (Even) |
| :---: | :---: | :--- | :--- | :--- | :--- | :---: | :---: |
| **1** | `3V` | `+3.3V` | 3.3 V power | Ground | `GND` | `G` | **2** |
| **3** | `3` | `PA9` | USART1_TX, I2C3_SDA, TIM1_CH2 | Ground | `GND` | `G` | **4** |
| **5** | `5` | `PA10` | USART1_RX, LPUART1_RX, TIM1_CH3 | Ground | `GND` | `G` | **6** |
| **7** | `7` | `PB6` | I2C1/I3C1_SCL, USART1_TX, TIM4_CH1 | FDCAN1_RX, TIM1_CH4, UART4_RX | `PA11` | `8` | **8** |
| **9** | `9` | `PB7` | I2C1/I3C1_SDA, USART1_RX, TIM4_CH2 | FDCAN1_TX, TIM1_ETR, UART4_TX | `PA12` | `10` | **10** |
| **11** | `11` | `PB8` | I2C1/I3C1_SCL, FDCAN1_RX, TIM4_CH3 | SPI2_NSS, FDCAN2_RX, TIM1_BKIN | `PB12` | `12` | **12** |
| **13** | `13` | `PB9` | I2C1/I3C1_SDA, FDCAN1_TX, TIM4_CH4 | SPI2_SCK, FDCAN2_TX, TIM1_CH1N | `PB13` | `14` | **14** |
| **15** | `15` | `PB10` | I2C2_SCL, USART3_TX, TIM2_CH3 | SPI2_MISO, USART1_TX, TIM1_CH2N | `PB14` | `16` | **16** |
| **17** | `17` | `PB11` | I2C2_SDA, USART3_RX, TIM2_CH4 | SPI2_MOSI, USART1_RX, TIM1_CH3N | `PB15` | `18` | **18** |
| **19** | `19` | `PC11` | SPI3_MISO, USART3_RX, UART4_RX | SPI3_SCK, USART3_TX, UART4_TX | `PC10` | `20` | **20** |

---

### On-Board Connections

The QSPI NOR Flash (`U3`, `W25Q128JVS`) is wired to `PO0` (`~CS`), `PO4` (`CLK`), and `PP0`–`PP3` (`IO0`–`IO3`). High-speed USB OTG_HS routes from `PM6` (`D+`) and `PM5` (`D-`) to pins 3 and 5 on the M.2 edge connector (`J1`), whilst `PM8` monitors the `M2_3V3` slot supply via a `10 kΩ / 100 kΩ` potential divider.

The USB OTG_FS port on the USB-C receptacle (`J4`) connects to `PM11` (`D+`) and `PM12` (`D-`). `VBUS_5V` presence is sensed on `PM14` through a `10 kΩ / 10 kΩ` divider (`R9`/`R10`), stepping `5 V` down to `2.5 V` nominal with ample headroom against `+5%` supply tolerances and hot-plug transients. User LED `D1` is driven active-high from `PB5` via a `1 kΩ` current-limiting resistor (`R13`). External clocking is provided by a `24 MHz` crystal (`Y1`) connected across `PH0` and `PH1`.

---

## LTspice Verification (Rev 1.1)

Prior to finalising Revision 1.1, the power stage, decoupling network, USB-C hot-plug behaviour, reset switch discharge, and crystal oscillator were simulated in LTspice using realistic parasitic parameters (`ESR`, `ESL`, inductor `DCR`, and MLCC DC-bias derating).

### 1. Buck Converter LC Filter & Feedback Compensation

AC analysis of the `TPS62A02` output LC filter (`L1` = `1 µH`, `C25` = `22 µF` + `+3.3V` rail decoupling) and the feedforward network (`R5` = `453 kΩ`, `R6` = `100 kΩ`, `C26` = `10 pF`). The filter shows a ~32 kHz corner frequency and ~68 dB switching-ripple attenuation at `2.2 MHz`, whilst `C26` provides up to `+44°` of phase boost around `80–85 kHz`.

<img src="https://veltolab-zone.b-cdn.net/m2_filter_ac.jpg" alt="Buck converter LC filter and feedback compensation Bode plot" width="720" />

### 2. +3.3V Power Distribution Network (PDN) Impedance

AC impedance sweep across the `+3.3V` decoupling network (`22 µF`, `2× 4.7 µF`, `4× 1 µF`, and `15× 100 nF`). Above `100 kHz`, impedance remains well below the `200 mΩ` target — staying under `20 mΩ` across the `1–100 MHz` band with no problematic anti-resonant spikes.

<img src="https://veltolab-zone.b-cdn.net/pdn_impedance.jpg" alt="+3.3V PDN impedance plot" width="720" />

### 3. USB-C Hot-Plug Transient & `VBUS` Sensing

Transient hot-plug simulation with a long USB cable (`1 µH` inductance). Without damping, inductive ringing pushed `/VBUS_5V` to `~6.3 V` even on a `400 nH` cable — exceeding the `6.0 V` absolute maximum rating of `TPS62A02`. Adding the unidirectional `5 V` TVS diode (`D2`) and parallel RC damper (`C33` = `10 µF` in series with `R15` = `1 Ω`) keeps `/VBUS_5V` below `5.9 V` at `1 µH`. In Rev 1.1, `R10` was also reduced from `15 kΩ` to `10 kΩ` so `PM14` stays safely within the `3.3 V` I/O window under all supply tolerances.

<img src="https://veltolab-zone.b-cdn.net/pm14_test.jpg" alt="USB-C hot-plug transient simulation for VBUS_5V and VBUS_SENS" width="720" />

### Additional Verified Checks

* **Reset Switch (`SW1`) Discharge Protection:** Adding a `100 Ω` series resistor (`R14`) between `/NRST` and `SW1` reduced the `C20` (`100 nF`) discharge spike from `~28.5 A` down to `33 mA`, preventing tactile switch contact erosion whilst pulling `/NRST` down to `~11 mV`.
* **24 MHz Crystal Startup (`Y1`):** Confirmed reliable Pierce oscillator startup with `C21`/`C22 = 15 pF` and parasitic trace capacitance.

---

## Bill of Materials (BOM)

### Active Components & Connectors

| Designator | Value / Part | Package | Qty | Requirements |
| :--- | :--- | :--- | :---: | :--- |
| `U1` | **STM32H7R3V8T6** | LQFP-100 (`14×14 mm`, `0.5 mm` pitch) | 1 | Microcontroller |
| `U3` | **W25Q128JVS** | SOIC-8 (`208-mil`, `5.3×5.3 mm`) | 1 | 128 Mbit QSPI NOR Flash, `2.7–3.6 V` |
| `U5` | **TPS62A02PDDC** | SOT-23-6 | 1 | Synchronous buck converter, `2 A` |
| `U2`, `U4` | **USBLC6-2SC6** | SOT-23-6 | 2 | USB ESD protection array (`U4` pin 5 tied to `/VBUS_5V`; `U2` pin 5 NC) |
| `D2` | **PESD5V0S1BA** (or `ESD5Z5.0`) | SOD-323 (or SOD-523) | 1 | Unidirectional `5 V` TVS diode on `/VBUS_5V` |
| `Y1` | **24 MHz** | SMD 3225 (`3.2×2.5 mm`, 4-pin) | 1 | 10–12 pF load capacitance (matched to `C21`/`C22 = 15 pF`) |
| `L1` | **1 µH** | SMD 1008 (`2520 Metric`) | 1 | **Strictly a shielded power inductor:** Isat ≥ 3 A, DCR < 80 mΩ |
| `D1` | **LED (Green / User)** | LED 0603 | 1 | User LED on `PB5` |
| `SW1` | **B3U-1000P** (or equivalent) | SMD tactile switch, SPST | 1 | `NRST` reset button |
| `J1` | **M.2 Key E (Edge)** | `M.2_2230-xx-E` | 1 | **DNP** (PCB edge fingers — do not populate) |
| `J4` | **HRO TYPE-C-31-M-12** | USB-C 16-pin (USB 2.0) | 1 | USB Type-C receptacle |
| `J6`, `J7` | **PinHeader 2×10** | `2.54 mm`, vertical | 2 | GPIO headers |
| `J3` | **PinHeader 1×5** | `2.54 mm`, vertical | 1 | SWD debug header |
| `J5` | **PinHeader 1×3** | `2.54 mm`, vertical | 1 | Power source selector (+ jumper shunt) |
| `J2` | **PinHeader 1×2** | `2.54 mm`, vertical | 1 | `BOOT0` header (+ jumper shunt) |

### Passive Components

| Designator | Value | Package | Qty | Notes |
| :--- | :--- | :--- | :---: | :--- |
| `C25` | **22 µF** | **0805** | 1 | DC-DC output capacitor (`X5R`/`X7R`, **≥ 10 V**) |
| `C24`, `C33` | **10 µF** | **0805** | 2 | DC-DC input capacitor (`C24`) & `/VBUS_5V` RC damping capacitor (`C33`, `X5R`/`X7R`, **≥ 16 V**) |
| `C32` | **10 µF** | 0603 | 1 | `M2_3V3` input filter (≥ 10 V) |
| `C8`, `C28` | **4.7 µF** | 0603 | 2 | `+3.3V` bulk decoupling (≥ 10 V) |
| `C9`–`C11` | **2.2 µF** | 0603 | 3 | `VCAP` stabilisation (**strictly Low ESR < 100 mΩ**, X5R/X7R) |
| `C12`, `C14`, `C16`, `C29` | **1 µF** | 0603 | 4 | Decoupling for `VDDA`, `VREFP`, `VBAT`, `VDD33USB` |
| `C1`–`C7`, `C13`, `C15`, `C17`–`C20`, `C23`, `C27`, `C30`, `C31` | **100 nF** | 0603 | 17 | Decoupling for `VDD`, `VDDXSPI1`, `DVDD`, `NRST`, `U3` |
| `C21`, `C22` | **15 pF** | 0603 | 2 | Crystal load capacitors for `Y1` (**C0G / NP0**) |
| `C26` | **10 pF** | 0603 | 1 | DC-DC feed-forward capacitor (**C0G / NP0**) |
| `R5` | **453 kΩ** | 0603 | 1 | DC-DC feedback divider (**1%**) |
| `R6`, `R12` | **100 kΩ** | 0603 | 2 | DC-DC feedback (`R6` — **1%**) & `M2_3V3` sense |
| `R1`, `R2`, `R7`–`R11` | **10 kΩ** | 0603 | 7 | `BOOT0`, `QSPI` (`~CS`, `IO2`, `IO3`) pull-ups/downs & `VBUS` dividers (`R9`/`R10` — **1%**) |
| `R3`, `R4` | **5.1 kΩ** | 0603 | 2 | USB Type-C `CC1`/`CC2` resistors (1%) |
| `R13` | **1 kΩ** | 0603 | 1 | Current-limiting resistor for `D1` |
| `R14` | **100 Ω** | 0603 | 1 | Current-limiting resistor in series with `SW1` (`NRST`) |
| `R15` | **1 Ω** | 0603 | 1 | Damping resistor in series with `C33` on `/VBUS_5V` |

---

## PCB Manufacturing Guidelines

The board uses a 4-layer stack-up: `F.Cu` carries top-side signal routing, `In1.Cu` is a solid `GND` reference plane, `In2.Cu` distributes the `+3.3V` rail, and `B.Cu` handles the remaining signals along with bottom-side components. When placing your order with a fab house, specify a board thickness of exactly **0.8 mm** — standard 1.6 mm FR-4 simply won't fit into an M.2 socket.

Go with **ENIG** for the surface finish, and make sure you tick **Gold Fingers** with a **bevelled edge** for the `J1` edge connector. Vias are best ordered fully covered in solder mask (**tented vias**).

---

## Hardware & Firmware Caveats

**Never enable `HSLV` mode.** Both `VDD` and `VDDXSPI1` run at `3.3 V` on this board. In datasheet DS14360 and application note AN5935, ST explicitly warns that setting `HSLV = 1` in the Option Bytes (`XSPI1_HSLV`) or `GPIOx_HSLVR` registers above `2.7 V` can permanently damage the microcontroller.

**Keep the internal `VREFBUF` disabled.** `VREFP` is tied straight to the `+3.3V` rail on this revision, so the internal voltage reference buffer must stay switched off in firmware.

**Mind the mechanical clearance in M.2 slots.** Because Rev 1.1 is a bring-up board (roughly 42 mm wide, with upright pin headers and double-sided component placement), it won't fit inside tight, low-profile laptop slots — shrinking it down to a proper M.2 2230 form factor is planned once this revision is verified. For now, use it in open SBC slots, roomy desktop motherboards, or via an M.2 Key E extender/riser cable. Always pop a nylon or plastic washer under the M.2 mounting screw so its metal head can't short out `J2` or `U5`.
