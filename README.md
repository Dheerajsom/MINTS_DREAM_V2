# MINTS-AI Dream V2

Dream V2 is a carrier board for the MINTS-AI environmental sensing nodes, built around the **Raspberry Pi**. It plugs onto the 40-pin GPIO header and connects particulate, CO₂, methane and climate sensors, plus Qwiic and SPI expansion ports, on one 79 × 79 mm two-layer board.

![Dream V2 in the KiCad PCB editor](images/pcb-editor.png)

| Top | Bottom |
| --- | --- |
| ![3D render, top](images/board-3d-top.png) | ![3D render, bottom](images/board-3d-bottom.png) |

*Parts without an available 3D model, such as the power switch, RGB LED, methane sensor and bulk capacitor, appear as bare pads in the renders.*

## What's new in V2

V2 keeps the same sensors, connectors and Raspberry Pi pinout as Dream V1, with a reworked layout:

### Changed

- **USB-C power input moved to the top edge.** In V1 the connector sat near the middle of the board. It is now beside the power switch.
- **New power switch.** A 3-pin NKK switch on the top edge replaces V1's 4-pin AB11AH-FC.
- **Methane sensor moved to the back.** The TGS2611 is now mounted on the underside of the board.
- **Updated routing.** The power and signal traces were rerouted around the new part positions, and the board is about 1 mm smaller on each side.

## Connectors

| Ref | Use | Interface | Header pins | Supply |
| --- | --- | --- | --- | --- |
| J3 | IPS-7100 particulate sensor | I²C bus 3 | 13 / 15 | 5 V |
| J5 | COZIR CO₂ sensor | UART | 8 / 10 | 3.3 V |
| J6 | COZIR or serial, Qwiic connector | UART | 8 / 10 | 3.3 V |
| J9 | Qwiic | I²C bus 1 | 3 / 5 | 3.3 V |
| J4 | Qwiic connector | I²C bus 3 | 13 / 15 | 5 V |
| J8 | Qwiic connector | I²C bus 4 | 16 / 18 | 5 V |
| J2 | Qwiic | I²C bus 5 | 29 / 31 | 3.3 V |
| J7 | SPI expansion | SPI0 | 19 / 21 / 23 / 24 | 5 V |
| J11 | USB-C power input | – | – | 5 V |

Also on the board: a BME280 climate sensor on I²C bus 5, a TGS2611 methane sensor read through an INA219 on I²C bus 4, and a WS2812B RGB LED on pin 12. Solder jumpers set the I²C addresses of the INA219 and BME280.

> **Check voltages before connecting a sensor.** J4 and J8 use the Qwiic connector shape but supply 5 V, so do not plug standard 3.3 V Qwiic modules into them. J3 also supplies 5 V, while its SDA and SCL lines go straight to 3.3 V GPIO.

## Files

| Path | Contents |
| --- | --- |
| `dreamV2.kicad_pro` | KiCad project (open this) |
| `dreamV2.kicad_sch` | Schematic |
| `dreamV2.kicad_pcb` | Board layout, a later revision than the V2.0 layout pictured above |
| `dreamV2.step` | 3D model of the board |
| `dreamV2_0_BOM.csv`, `bom/ibom.html` | Bill of materials and interactive BOM |
| `exports/`, `exports.zip` | Gerber and drill files |
| `nextpcb/`, `exports-NEXTPCB/` | NextPCB fabrication and assembly files |
| `dreamV2-backups/` | KiCad project backups |

The fabrication files keep the original `dreamV1_0` file prefix.

Open the project in **KiCad 9 or newer**. Some footprints come from the [SparkFun KiCad libraries](https://github.com/sparkfun/SparkFun-KiCad-Libraries).

## Credits

Dream is a MINTS-AI team project by Lakitha Wijeratne, John Phelan, Leonardo Murillo, Dheeraj Somashekar and Rittik Patra.

Other versions: [Dream V4](https://github.com/Dheerajsom/MINTS_DREAM_V4) and the [MINTS PCB repository](https://github.com/mi3nts/PCBMints2025), which includes V1 and V3.

## License

[MIT](LICENSE)
