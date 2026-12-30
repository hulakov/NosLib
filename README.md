# NosLib

KiCad symbols, footprints and 3D models for parts that KiCad does not ship, or that needed changes. They are used in projects such as [NosClock](https://github.com/hulakov/NosClock), a nixie tube clock.

The library needs **KiCad 10**.

## Installation

1. Clone the repository:
   ```
   git clone https://github.com/hulakov/NosLib.git
   ```
2. In KiCad, open **Preferences → Configure Paths** and add the variable `NOSLIB_DIR` with the path to the cloned folder. The projects and the 3D models use this variable.
3. Projects that already list these libraries, like NosClock, now work. For your own project, add the libraries you need:
   - **Preferences → Manage Symbol Libraries**: for example `${NOSLIB_DIR}/NosDisplay.kicad_sym`
   - **Preferences → Manage Footprint Libraries**: for example `${NOSLIB_DIR}/NosDisplay.pretty`

Keep the nickname the same as the file name (`NosDisplay`), because the symbols refer to their footprints by it.

If you use `kicad-cli`, set `NOSLIB_DIR` as an environment variable too.

## Symbols

| Library | Symbol | Part |
|---|---|---|
| `NosAudio` | `NS4168` | 2.5W mono class-D audio amplifier with I2S input |
| `NosDisplay` | `HV5222PJ` | 32-channel high-voltage serial-to-parallel driver, PLCC-44 |
| | `SK6812MINI_ALI` | Addressable RGB LED, AliExpress variant, [see the note](#sk6812mini_ali) |
| `NosPower` | `BP2876` | BPS BP2876, SOIC-8 with 7 pins |
| | `BP2956XS` | BPS BP2956XS, SOIC-8 |
| | `BP8501CH` | BPS BP8501CH, SOIC-8 |
| | `MP2307DN-LF-Z` | 3A adjustable buck converter, SOIC-8 with a thermal pad |
| | `MT9284-28J` | Boost LED driver, 28V overvoltage protection, SOT-23-6 |
| `NosRadio` | `E28-2G4M12XX` | SX1281 2.4GHz LoRa module, SPI |
| `NosSense` | `ICM-20689` | 6-axis accelerometer and gyroscope, QFN-24, [see the note](#icm-20689) |
| | `ICM-42688-PC` | 6-axis accelerometer and gyroscope, LGA-14 |
| | `SCD41_Module` | CO2, temperature and humidity module, 13.4 × 21.6 mm, I2C |
| | `VEML7700` | Ambient light sensor, I2C |

Many symbols have the datasheet embedded: select the symbol and press `D` to open it.

## Footprints

| Library | Footprint | Part |
|---|---|---|
| `NosDisplay` | `nixies-us-IN-12` | IN-12 nixie tube |
| `NosInputOutput` | `SW_SSSS811101` | Alps SSSS811101 slide switch |
| | `TerminalBlock_Phoenix_MKDS-1,5-2-5.08…` | Phoenix screw terminal, 2 pins, 5.08 mm |
| | `TerminalBlock_Phoenix_MKDS-1,5-3-5.08…` | Phoenix screw terminal, 3 pins, 5.08 mm |
| | `TestPoint_Pad_1.0x1.0mm` | Square test pad |
| | `USB_C_Receptacle_16P_THT_Vertical_H6.5mm` | Vertical USB-C socket, USB 2.0, all pins through-hole |
| `NosPackage` | `D_SMA_Mark` | SMA diode with a diode mark on the silkscreen |
| | `D_SOD-123F_Mark` | SOD-123F diode with a diode mark |
| | `LED_0805_2012Metric_Mark` | 0805 LED with a diode mark |
| | `SOIC-8-1EP…_ThermalVias` | SOIC-8 with a thermal pad and vias under it |
| `NosPower` | `BAT_CH291-1220LF` | CR1220 battery holder |
| | `LNK302PN-SOIC-8…` | SOIC-8 for the LNK302 |
| `NosRadio` | `E28-2G4M12SX` | E28 LoRa module |
| `NosSense` | `SCD41_Module_13.4x21.6mm` | SCD41 module |
| | `VEML7700` | VEML7700 light sensor, lens up |

On the footprints with a diode mark, the bar is the cathode (pad 1).

The `.3dshapes` folders hold the 3D models. Two of them have no footprint here, use them with the KiCad ones: a PLCC-44 socket (`NosPackage.3dshapes`) and a 4-pin vertical PicoBlade 53047 connector (`NosInputOutput.3dshapes`).

## Notes

### SK6812MINI_ALI

The SK6812MINI LEDs sold on AliExpress may have a different pin order from the official part. This symbol is for that variant: 1 VDD, 2 DOUT, 3 VSS, 4 DIN. For the official part, use the symbol that comes with KiCad. Check your LEDs before you order a board.

### ICM-20689

The footprint set in this symbol is not part of this repository. Choose a QFN-24 4 × 4 mm, 0.5 mm pitch footprint yourself. The manufacturer advises not to solder the center pad.
