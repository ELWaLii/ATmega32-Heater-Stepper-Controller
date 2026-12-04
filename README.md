# ATmega32 Heater + Stepper Controller

A bare-metal, closed-loop controller built around an **ATmega32** (DIP-40, 16 MHz): a PID-controlled 220 V AC heater and an encoder-corrected stepper motor, with galvanic isolation between the mains stage and the 5 V logic. Designed to be **100 % through-hole, single-layer (B.Cu), hand-solderable**, and buildable from parts that are easy to find in the Egyptian electronics market.



> **⚠ Mains voltage warning.** Part of this design connects to 220 V AC and can kill. It has **not** been safety-certified. Build and test only if you know how to work safely with mains: use an isolation transformer and an earth-leakage breaker (RCD) for bring-up, keep the 6 mm mains/low-voltage clearance, bond protective earth (PE) to the enclosure, heatsink and heater body, and fit the independent thermal cutout. Use at your own risk.

## Features

**Temperature control**
- K-type thermocouple (ungrounded tip) read through a **MAX6675** over SPI (0.25 °C steps).
- Setpoint **0–100 °C** from a potentiometer, held by a **PID** with anti-windup and integral separation.
- Heater driven through a **MOC3041** zero-cross opto-triac and a **BTA16** triac, using a 2 s time-proportional ("slow PWM") window.

**Speed control**
- Stepper (NEMA 17/23) through a **TB6600** driver module (or a DRV8825 for small motors).
- Setpoint **450–550 RPM** from a second potentiometer.
- Acceleration ramp on a glitch-free Timer1 step generator, plus a slow integral trim from a **600 PPR quadrature encoder** (INT0/INT1, x4 decoding).

**Interface**
- 20x4 I2C LCD (PCF8574): setpoint vs actual temperature and speed, heater power, motor state, faults.
- START/STOP button, status LEDs, and a serial console (38400 8N1).

**Safety and robustness**
- Safe boot: heater off, stepper driver disabled.
- Hardware E-stop interlock that cuts the opto-triac LED supply independently of the firmware.
- Faults: thermocouple open, over-temperature (110 °C latch), "no heating" watchdog, motor stall, encoder lost, thermocouple spike filter.
- Watchdog timer, brown-out detection, I2C bus recovery.
- Settings saved to EEPROM in two CRC-protected slots (safe against a power cut during a save), an event log of the last 8 faults/resets, and a latched acknowledge: an over-temperature, "no heating" or watchdog event must be acknowledged by the operator after a power cycle before the heater can run again.
- Separate series thermal cutoff (KSD301) in the heater circuit, independent of the microcontroller.

## Hardware

| Block | Parts |
|---|---|
| Controller | ATmega32-16PU, 16 MHz crystal, ISP header (USBasp) |
| Power | 24 V / 5 A SMPS (external), LM7805 for 5 V, TVS, reverse/back-feed diode |
| Mains input | Fuses (2 A PSU branch, 10 A heater branch), 14D471K MOV, 100 nF X2 capacitor |
| Heater stage | MOC3041M, BTA16-600B, RC snubber, BC337 driver, E-stop interlock |
| Sensing | MAX6675 module, K-type thermocouple, 2x 10 kΩ pots, 600 PPR encoder + 74HC14 Schmitt conditioning |
| Motion | TB6600 (or DRV8825) driver, 4-pin motor terminal |
| HMI | 20x4 I2C LCD, push button, 3 LEDs, UART header |

The KiCad schematic and PCB are in `hardware/` (KiCad 8/9). PCB rules: 1 oz copper, B.Cu only, 0.3 mm clearance for logic, 2 mm tracks for 24 V, 6 mm clearance between mains and low-voltage nets, and an `Edge.Cuts` slot under the MOC3041.

### Pin map

| Function | ATmega32 pin |
|---|---|
| Temperature setpoint pot | PA0 (ADC0) |
| Speed setpoint pot | PA1 (ADC1) |
| Heater drive (to BC337 / MOC3041) | PB0 |
| E-stop sense | PB2 |
| MAX6675 chip select | PB4 |
| SPI MOSI / MISO / SCK (shared with ISP) | PB5 / PB6 / PB7 |
| I2C SCL / SDA | PC0 / PC1 |
| START button | PC2 |
| Alarm / heat / motor LEDs | PC3 / PC4 / PC5 |
| UART RX / TX | PD0 / PD1 |
| Encoder A / B | PD2 (INT0) / PD3 (INT1) |
| Driver ENA / STEP / DIR | PD4 / PD5 (OC1A) / PD6 |

Set the TB6600 DIP switches to **1/4 microstep** to match `MICROSTEP` in `config.h` (if you use a DRV8825: M1 = +5 V, M0 = M2 = GND). Fit only one of the two driver options.

## Repository layout

```
hardware/             KiCad project (schematic, PCB, BOM, Gerbers)
atmega32_fw_phase1/   Bring-up firmware: drivers, LCD, sensors, UART test console
atmega32_fw_phase2/   Closed-loop control: PID, stepper ramp, encoder speed trim
atmega32_fw_phase3/   Production firmware: EEPROM settings, event log, CLI (latest)
docs/                 Schematic 
```

## Building and flashing the firmware

Requires `avr-gcc`, `avr-libc`, `avrdude` and `make`, and a USBasp programmer.

```sh
cd atmega32_fw_phase3
make            # build fw.hex
make probe      # check the chip answers (signature 0x1e9502)
make fuses      # ONE TIME: external 16 MHz crystal, BOD 4.0 V, JTAG off
make flash      # program the firmware
```

> `make fuses` writes `lfuse=0x3F`, `hfuse=0xC1`. Check them in a fuse calculator first. If the crystal circuit is faulty the chip stops answering until an external clock is applied. Programming the fuses is done once; run `make probe` first.

## Serial console (38400 8N1)

Type a line and press Enter:

| Command | Action |
|---|---|
| `run` / `stop` | Start / stop heater and motor (same as the START button) |
| `heater on\|off`, `motor on\|off` | Control one loop |
| `status` | One status line (also printed every second) |
| `get` | Show settings |
| `set <name> <value>` | `kp ki kd trimki accel hmax toff`, applied live |
| `save` / `load` / `defaults` | EEPROM settings |
| `ack` | Acknowledge a latched event (or hold START for 2 s) |
| `clear` | Clear a motor fault |
| `log` | Fault and reset history |
| `scan`, `enc0`, `dir`, `ver`, `help` | I2C scan, zero encoder, direction, version, help |

Example: `set kp 6.5`, then `save`.

**Calibrating temperature:** put the probe in an ice-water slurry, wait for the reading to settle, correct it with `set toff <value>`, then `save`.

## Tests (no AVR needed)

The control logic (PID, ramp, stall detector), EEPROM storage (including simulated power loss mid-save and corrupted slots) and the command parser are tested on a PC:

```sh
cd atmega32_fw_phase3
make test
```

`sim_pid.c` simulates the heater PID on a first-order plant. Edit its plant constants to match your own heater before choosing gains.

## Known limitations

- The MAX6675 is accurate to about ±2 °C; the offset calibration is single-point.
- If the MAX6675 data line sticks low it reads 0.00 °C; the "no heating" watchdog and the hardware thermal cutout are the protection.
- At 550 RPM the encoder interrupt rate is about 22 kHz; keep other interrupt load small.
- The DRV8825 option only suits small (NEMA 17) motors.
- No PID auto-tune; tune with the console or the simulator.

## Status

- [x] Schematic
- [ ] PCB layout and fabrication
- [ ] Hardware bring-up (Phase 1 firmware)
- [ ] Closed-loop tuning (Phase 2)
- [ ] Soak testing (Phase 3)



## Author

Mostafa Ashraf Waliallah
